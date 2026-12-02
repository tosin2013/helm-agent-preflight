# helm-agent-preflight

[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/helm-agent-preflight)](https://artifacthub.io/packages/search?repo=helm-agent-preflight)

Offline Helm upgrade qualification with deterministic security checks.

**Status:** Hackathon MVP (PRD v0.3)

## How it works

```
  Human / CI / AI Agent (OpenCode, Claude Code, …)
         │
         │  "Qualify this Helm upgrade"
         ▼
  ┌──────────────────────────────────────────────────────┐
  │            helm preflight upgrade                    │
  │                                                      │
  │  ① helm template baseline   ──┐                      │
  │  ② helm template candidate  ──┤  diff                │
  │  ③ Δ added / modified / removed resources           │
  │  ④ conftest test  (Rego policies, offline)           │
  │                                                      │
  │  Verdict  : PASS · BLOCK · INDETERMINATE             │
  │  Fingerprint: sha256:…  (tamper-evident)             │
  │  No cluster access · No network · No deployment      │
  └──────────────┬───────────────────────────────────────┘
                 │  Versioned JSON report
        ┌────────┴──────────┐
        │                   │
     PASS (exit 0)       BLOCK (exit 2)
        │                   │
  Human authorizes    Agent proposes smallest fix
        │             → re-run preflight → PASS
        ▼                   │
  helm upgrade         Human reviews & authorizes
  (actual deploy)
```

## Quick start

```bash
# Install
helm plugin install https://github.com/tosin2013/helm-agent-preflight

# Run offline qualification
helm preflight upgrade \
  --from  ./baseline-chart \
  --to    ./candidate-chart \
  --release-name my-app \
  --namespace    production \
  --kube-version 1.37
```

## OpenShift support

The plugin works with any Kubernetes distribution including OpenShift. Pass the
Kubernetes version that matches your OpenShift release via `--kube-version`:

| Platform | Kubernetes | `--kube-version` |
|----------|------------|-----------------|
| Kubernetes (latest stable) | **1.37** | `--kube-version 1.37` |
| Kubernetes 1.36 | 1.36 | `--kube-version 1.36` |
| **OpenShift 5.0** | **1.37** | `--kube-version 1.37` |
| OpenShift 4.23 | 1.36 | `--kube-version 1.36` |
| OpenShift 4.22 | 1.35 | `--kube-version 1.35` |
| OpenShift 4.21 | 1.34 | `--kube-version 1.34` |
| OpenShift 4.20 | 1.33 | `--kube-version 1.33` |
| OpenShift 4.19 | 1.32 | `--kube-version 1.32` |

The tool runs `helm template` offline — no cluster connection, no OpenShift API
server, no credentials. The same security rules (RBAC wildcards, privileged
containers, host namespaces) apply to both Kubernetes and OpenShift workloads.

## Demos

```bash
bash demo.sh            # 6 offline scenarios: PASS, BLOCK, INDETERMINATE, secrets, determinism
bash demo-agent.sh      # AI agent session using OpenCode + SKILL.md protocol
bash demo-minikube.sh   # live cluster demo: preflight blocks bad charts before helm runs
```

### Offline qualification: PASS and BLOCK

![offline demo](demos/offline.gif)

### AI agent session (OpenCode + SKILL.md protocol)

The agent demo shows the full real-world workflow:

1. **Live app** — `webapp` is already running in the cluster (`kubectl get pods -n staging`)
2. **Bad candidate** — the chart the team wants to deploy has wildcard RBAC (`apiGroups/resources/verbs: ["*"]`)
3. **Agent qualifies offline** — OpenCode runs `preflight upgrade`, reads the JSON verdict, returns **🚫 BLOCK** with an exact diff fix
4. **Cluster still clean** — `kubectl get clusterrole` confirms the bad rules never landed

![agent demo](demos/agent.gif)

<details>
<summary>Re-record or play the terminal recordings</summary>

```bash
# Play locally (pip install asciinema)
asciinema play demos/offline.cast
asciinema play demos/agent.cast

# Re-record casts (headless-safe, no display needed)
make demo-record-asciinema

# Re-render GIFs from casts (requires agg: https://github.com/asciinema/agg)
make demo-render-gif
```

</details>

## What it does

`helm preflight upgrade` renders both a baseline (current) and candidate (new)
Helm chart locally using `helm template`, diffs the resulting Kubernetes
resources, evaluates security invariants against a policy, and emits a versioned
JSON report.

**No cluster access, no network calls, and no deployment occur.**

## What it cannot guarantee

- Production deployment success (offline only)
- Complete Kubernetes security certification
- Safety of configurations not covered by the active policy

## Install

```bash
# 1. Install conftest (required for Rego policy evaluation)
brew install conftest                    # macOS / Linux (Homebrew)
# or: https://www.conftest.dev/install/

# 2. Install the Helm plugin
helm plugin install https://github.com/tosin2013/helm-agent-preflight --verify=false
```

The install hook downloads the platform binary from GitHub Releases automatically.

**Build from source:**

```bash
git clone https://github.com/tosin2013/helm-agent-preflight
cd helm-agent-preflight
make build
helm plugin install .
```

## Usage

```bash
helm preflight upgrade \
  --from        ./examples/safe-upgrade/baseline \
  --to          ./examples/safe-upgrade/candidate \
  --release-name my-release \
  --namespace   production \
  --kube-version 1.37 \
  [--values     values.yaml] \
  [--policy     policies/baseline.yaml] \
  [--output-file report.json]
```

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | PASS — all configured offline checks passed |
| 2 | BLOCK — at least one enforced policy was violated |
| 3 | INDETERMINATE — required verification could not be completed |
| 4 | Error — tool execution failure |

## Security rules (P0)

| Rule | Trigger | Verdict |
|------|---------|---------|
| RBAC-001 | Wildcard `*` in ClusterRole/Role resources | BLOCK |
| RBAC-002 | Wildcard `*` in ClusterRole/Role verbs | BLOCK |
| WORK-001 | `securityContext.privileged=true` | BLOCK |
| WORK-002 | `spec.hostNetwork=true` | BLOCK |
| WORK-003 | `spec.hostPID=true` | BLOCK |
| WORK-004 | `spec.hostIPC=true` | BLOCK |
| WORK-005 | hostPath volume mount | BLOCK |
| WORK-006 | `allowPrivilegeEscalation=true` | BLOCK |
| HOOK-001 | Upgrade hook without hook-delete-policy | WARN |

Pre-existing violations (present in both baseline and candidate) are reported but
do not change PASS to BLOCK — only newly introduced violations cause BLOCK.

## Example output

```json
{
  "schema_version": "1.0.0",
  "verdict": "BLOCK",
  "security_findings": [
    {
      "rule_id": "RBAC-001",
      "severity": "CRITICAL",
      "object": {"kind": "ClusterRole", "name": "my-release-admin"},
      "message": "Wildcard (*) in RBAC resources grants access to all resource types",
      "verdict_contribution": "BLOCK",
      "pre_existing": false
    }
  ],
  "fingerprint": "a3f9c1b8...",
  "run_metadata": {"no_cluster_credentials": true, "no_deployment_occurred": true}
}
```

## Human runnable

No LLM or API key required. Any human can run `helm preflight upgrade` directly.

## OpenCode AI agent integration

The project ships a portable skill at `skills/helm-preflight/SKILL.md` and a
project-level `opencode.json` that automatically loads it when you run OpenCode
from the project directory.

**Run an agent session:**

```bash
# From the project directory (opencode.json is auto-loaded)
opencode run \
  --file skills/helm-preflight/SKILL.md \
  "Qualify the Helm upgrade from examples/rbac-escalation/baseline \
   to examples/rbac-escalation/candidate, release demo-app, \
   namespace default, Kubernetes 1.37"
```

OpenCode reads the SKILL.md, calls `preflight upgrade` via its shell tool,
reads the JSON report, and returns the verdict and findings. It never
invents or assumes the security verdict — the tool decides.

**Configure your model** (`~/.config/opencode/opencode.json`):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "litellm/claude-sonnet-4-6",
  "providers": {
    "litellm": {
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://your-litellm-proxy/v1",
        "apiKey":  "your-api-key"
      }
    }
  }
}
```

See `demo-agent.sh` to run the full demonstration.

## Agent skill

See `skills/helm-preflight/SKILL.md` for the portable agent skill protocol.

## License

Apache-2.0 — Copyright The helm-agent-preflight Authors

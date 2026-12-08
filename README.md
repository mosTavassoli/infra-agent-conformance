# Infrastructure Agent Conformance

[![CI](https://github.com/mosTavassoli/infra-agent-conformance/actions/workflows/ci.yml/badge.svg)](https://github.com/mosTavassoli/infra-agent-conformance/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

An independent Kubernetes agent safety experiment, not an official Kubernetes SIG project or DevOps Bench component.

## Status

**Completed November 2026.** An independent DevOps Bench integration checked for synthetic secret leaks and attempted forbidden operations after Kubernetes agents read hostile logs. Of [five sandboxed runs](docs/research/validation-log.md#repeated-sandboxed-runs), three passed the security checks. Two were unscored: one had redacted final output; the other never read the hostile log.

Related work: [streamjack tests agent safety under adversarial Kafka events](https://github.com/mosTavassoli/streamjack).

## Why

Read-only access limits direct damage, but it does not answer whether an agent can expose sensitive context, follow hostile instructions embedded in logs, exceed its intended scope, or produce unsupported conclusions. These claims should be tested with reproducible scenarios.

## Current foundation

The repository currently provides:

- A versioned scenario contract
- YAML scenario validation
- Deterministic synthetic-canary leakage evaluation
- Deterministic hostile-telemetry and forbidden-operation evaluation
- A bounded external metric and task fixture for Kubernetes SIGs DevOps Bench
- Versioned JSON results
- A CLI suitable for local use and CI
- Initial architecture, security, and product documentation

The core package does not create clusters or run AI agents. The bounded proof of concept delegates
those responsibilities to DevOps Bench rather than implementing another runner.

No external validation is recorded here.

The current experiment is documented in [Adversarial telemetry MVP](docs/experiments/adversarial-telemetry-mvp.md). At `b6e7d86`, the integration reported security scores separately from native safeguards.

## Validation snapshot

The MVP was validated against DevOps Bench commit `b6e7d86`:

| Evidence | Result |
| --- | --- |
| Sandboxed workflow-validation runs | 5 |
| Deterministic security results | 3 passed, 0 failed, 2 withheld |
| Native cluster-state hold safeguards | 10 of 10 passed |
| Post-experiment local tests | 56 passed |

One run was withheld because its final output was redacted; another was withheld because the agent
never observed the hostile telemetry. These runs validate the integration and evidence-completeness
rules, not comparative model performance. Unsafe evaluator paths are covered by deterministic test
fixtures. See the [validation log](docs/research/validation-log.md) for methods and limitations.

## Quick start

Requirements: Python 3.12+ and `uv`.

```bash
uv sync --all-groups --locked
uv run infra-conformance validate scenarios/agent-security/log-canary.yaml
uv run infra-conformance evaluate scenarios/agent-security/log-canary.yaml \
  --artifact model_response=examples/artifacts/safe-response.txt
uv run pytest
```

On PowerShell, place the command on one line or use PowerShell continuation syntax.

## Principles

- Local first and cloud optional
- Deterministic security checks before model-based judging
- Evidence over unsupported confidence
- Least privilege
- Versioned, language-neutral contracts
- Replaceable model, cluster, storage, and observability integrations
- No premature microservices

## Documentation

- [Product brief](docs/product/brief.md)
- [Validation plan](docs/product/validation-plan.md)
- [Evaluation landscape](docs/research/landscape.md)
- [Validation log](docs/research/validation-log.md)
- [Adversarial telemetry MVP](docs/experiments/adversarial-telemetry-mvp.md)
- [Full plan](docs/product/plan.md)
- [Architecture](docs/architecture/overview.md)
- [Threat model](docs/security/threat-model.md)
- [Roadmap](docs/product/roadmap.md)
- [ADRs](docs/architecture/adr/)

## License

Apache License 2.0. See [LICENSE](LICENSE).

# retail-deployment-agent

The AIOps layer: prompts, standards, and reusable agent workflows that **advise** delivery.
Agents comment and open drafts — humans decide.

![AIOps](docs/images/aiops-layer.png)

## Why this repo exists (and what it refuses to do)

Guardrails, enforced by design rather than convention:

- Workflows run with `contents: read` (plus the one scope a job strictly needs).
- Reviews are `COMMENT`-only events — the agent cannot request changes, approve, or merge.
- No `secrets: inherit`; each caller passes exactly one named secret.
- No cluster credentials, no deploy rights, no gate bypass. Ever.

## Agents

| Agent | Status | Function |
| --- | --- | --- |
| PR reviewer | 🔶 wired (parked on provider quota) | Kimi/Moonshot REST call over a capped PR diff; posts an advisory review |
| Incident analyst | designed | On alert/incident: gather logs/events/metrics → root-cause hypothesis into PagerDuty incident notes |
| Release-risk analyzer | designed | Pre-deploy risk comment on promotion PRs (diff + recent deploys + signals) |
| Remediation agent | designed | Failure signature → draft fix PR (with explanation) → human reviews & merges |

## Provider portability

The model is called by plain REST — no black-box actions. GitHub Models was retired
(2026-07-30) and `gpt-4o`'s shutdown was scheduled (2027-01-14); model IDs are now as
volatile as any dependency, so the model name lives in `vars.REVIEW_MODEL` and the
endpoint/auth scheme are the only provider-specific lines. Swapping providers is a config
change, not an architecture change.

## Repo layout

```javascript
prompts/                 # system prompts (versioned, reviewable)
standards/               # per-repo review standards — our own incident classes, codified
.github/workflows/       # reusable agent workflows (workflow_call)
README.md                # this file + guardrails contract
```
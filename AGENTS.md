# foundryLab — Agent Guidance

## Diagram maintenance

Update the [solution flow](README.md#solution-flow) in the same PR when a depicted
trigger, decision, handoff, store or outcome changes. Check its source links and
preview the diagram. An internal refactor that changes neither needs no redraw.

## Project type

Microsoft Foundry experiment lab. Each subfolder under `agents/` is a separate
Foundry agent with its own purpose, deployment, and evaluation suite.

## Where things live

| What | Where |
|------|-------|
| Cross-agent docs (vision, comparison, learnings) | `docs/` |
| Individual agent code | `agents/<agentName>/` |
| Shared Azure infra (Foundry project, App Insights) | `shared/infrastructure/` |
| Shared Python helpers | `shared/lib/` |
| Cross-agent scripts | `scripts/` |

## Coding standards

- **Python 3.11** for all Foundry agent code
- **Bicep** for any Azure resources (no Terraform, no ARM)
- **DefaultAzureCredential** for all Azure SDK access — never API keys
- **Type hints required** in Python code
- **Pytest** for tests, **Foundry evals** for agent quality
- Secrets in `.env` (gitignored), template in `.env.example`

## Cost discipline

- Default model: `gpt-6-luna` (`2026-09-22`), bounded output and no reasoning for routine work
- Premium candidate: `gpt-6-sol` (`2026-09-22`) only for bounded, explicitly selected synthesis
- Chat Completions function tools require `reasoning_effort='none'` on both GPT-6 deployments.
  Pure Sol synthesis can use `low`; use `max_completion_tokens`, not `max_tokens`.
- Shared deployments are pay-per-token, not free. The approved pilot targets at most
  $10/month incremental inference within the lab's $80/credit-cycle ceiling.
- `gpt-4o`, `gpt-4o-mini` and `gpt-4.1` retire on 2027-04-14. Their deployments were
  deleted on 2026-12-14 with the owner's approval after 60 days without traffic
  (nauroLabs-github#447), so lab-memory v1 (`gpt-4o-mini`) can no longer run; v2 on
  `gpt-6-luna` has been the latest version since 2026-12-14. Do not redeploy them; no new
  code, default, or test may target them.
- Speech-to-text uses `gpt-transcribe` (`2026-07-28`, GA until 2028-02-01) at capacity 5,
  half of the subscription's 10-unit swedencentral quota; the personal-agents account
  uses the other 5. Its response reports usage as audio seconds, not tokens.
  `gpt-4o-mini-transcribe` (`2025-12-15`) retires on 2027-06-15; no new code, default or
  test may target it. Its idle deployment and the Whisper `001` deployment were deleted on
  2026-12-14 after every consumer had moved (nauroLabs-github#447); do not redeploy either.
- Run `scripts/evaluate_model_refresh.py` only with synthetic fixtures and its cost ceiling;
  the five-case gate proves compatibility, not superiority on customer workloads.
- No always-on containers — use scheduled jobs or hosted agents on demand
- No Bing Grounding ($35 / 1000 queries) — use direct API calls
- Vector store / file search: only enable if RAG quality demands it

## When working on an agent

1. Read the agent's `README.md` first — it has the plan, schema, and acceptance criteria
2. Check `docs/comparison.md` to see what we've learned about Foundry already
3. Update `docs/learnings.md` after every meaningful insight
4. Update `docs/pricing-notes.md` with actual costs after deployment

## Skills to invoke

- `microsoft-foundry` — for deploying, evaluating, optimizing agents
- `azure-identity-py` — for credential setup
- `azure-monitor-opentelemetry-py` — for observability
- `nauro-ops` — when checking how foundryLab impacts overall lab cost

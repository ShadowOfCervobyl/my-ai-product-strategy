# Doggio+ vendor kill switch

**Portability: Partial.** Doggio documents one generation gateway, OpenRouter, with an OpenAI-compatible interface. Retrieval uses a separate 384-dimensional embedding model. This gives the team a plausible migration path. A tested second gateway and a timed recovery drill remain unverified. [API specification](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/api-spec.md) · [Consult decision record](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/decisions/ADR-026-behaviour-consult-public-share.md)

| Dimension | Documented state | Risk | Proposed action within 48 hours |
|---|---|---|---|
| Provider | OpenRouter serves generation. Edge AI supplies gte-small embeddings. | High | Identify which consult requests incur charges. Test a second compatible generation endpoint in staging with synthetic cases. |
| Abstraction | A shared provider module handles model selection. AI features reuse a retrieval entry point. | Medium | Run the same request through an alternative adapter. Check structured output, citations and error handling. |
| Routing | Admin and user requests follow different routes. Paid fallback has per-user and daily caps, with a no-retention route for sensitive inputs. | Medium | Exercise timeout, quota and no-retention cases. Verify the consult feature flag and fallback behaviour separately. |
| Evaluation | The design specifies deterministic scoring, a partial report on weak retrieval and a corpus-coverage gate. Cross-vendor parity is unverified. | High | Replay trainer-reviewed cases covering each flagged dimension and thin-source cases. Block rollout for unsupported advice or broken output. |

## If OpenRouter doubles pricing

**First day:** Calculate the change in cost per completed report from actual paid-route usage. Check caps and suspend paid fallback if spending breaches the approved budget. In staging, turn off the consult with the documented NEXT_PUBLIC_AI_BEHAVIOR_CONSULT_ENABLED flag, applying the configuration through the normal deployment process. Check that the consult entry point closes and owner listing discovery and test booking still work. Separately test the consult with generation unavailable. The documented weak-retrieval fallback alone does not establish outage behaviour.

**Second day:** Compare cost, groundedness, retention settings and latency on the staging replacement. Switch only after it passes the same cases. Otherwise keep the affected AI feature disabled while the marketplace workflow remains available, subject to a smoke test. Use the break-even rule from [Lab 1](../01-the-bet/prototype.md) to decide whether to resume paid generation.

## If OpenRouter launches a competing consult

The gateway could reproduce a report, but would need verified local providers, accurate slots and trainer participation to reproduce Doggio’s proposed handoff. Doggio’s defence is to make the handoff measurably better by collecting trainer-confirmed fit after completed sessions. The pilot must establish whether owners benefit. [Doggio product requirements](https://github.com/ShadowOfCervobyl/doggio/blob/main/product/PRD.md)

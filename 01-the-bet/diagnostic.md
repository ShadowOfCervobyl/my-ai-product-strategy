# Three-Axis Vulnerability Diagnostic

## Product

**Product** — doggio is a pre-launch Czech marketplace for verified, force-free dog trainers and kindergartens. The planned owner journey covers provider discovery, booking and prepayment. The public site collects early-access interest and links to a demo with sample profiles. [Landing page](https://doggio.cz/) The PRD specifies provider tools for managing listings, availability, bookings and payments.

**Your Role** — PM and founder (confirmed by the founder).

**Scope** — The Doggio+ behaviour micro-consult and its handoff to a verified trainer in one Czech pilot city. These provisional scores express the PM exercise’s pre-launch assessment. On the five-point scale, 1 indicates little supporting evidence or exposure, 3 indicates partial support or exposure, and 5 indicates strong support or exposure. Named attackers below are candidate scenarios for discussion. For moat and data, 5 means strongest. For exposure, 5 means most exposed.

## Scores

### Contextual Moat — 2/5

**Score rationale** — The PRD places provider listings, availability and prepaid bookings in one workflow. Whether providers rely on that workflow enough to stay is open. Repeat-booking rates and provider calendar usage would help establish switching costs.

**Named attacker** — Google Maps already captures local discovery and supports booking through eligible providers in some markets. A deeper integration with trainers' scheduling tools could capture doggio's first booking before the owner builds a history there. [Google Maps booking](https://support.google.com/maps/answer/9322362)

### Data Advantage — 1/5

**Score rationale** — The API specification documents consult-start, report-completion and payment-authorisation events. These can describe a funnel. Establishing a data advantage requires evidence that using prior cases improves later recommendations, such as a measured improvement in trainer-confirmed fit. [Analytics specification](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/api-spec.md)

**Named attacker** — Dogo already uses questionnaire inputs to deliver personalised training plans. It could compete for the same owner intent by extending that flow to trainer referrals. [Dogo onboarding](https://onboarding.dogo.app/)

### Platform Exposure — 3/5

**Score rationale** — A general assistant can already answer questions and help find nearby businesses, so personalised advice and discovery are exposed. A switch to a scored questionnaire with a standard report remains feasible because doggio already documents a deterministic fallback. Verified force-free supply and real availability still need to sit behind the report for the handoff to work.

**Named attacker** — OpenAI could combine ChatGPT's local business discovery with standardised dog-behaviour intake and referrals. This is a scenario for the lab. [Businesses in ChatGPT](https://openai.com/business/businesses-in-chatgpt/)

## Top Vulnerability

Local trainer availability is the first risk to test because even a useful report cannot deliver a booking without a suitable open slot. The PRD requires five active pilot-city listings before spending on owner acquisition. That count includes kindergarten listings and says nothing about whether a particular owner can book a suitable trainer. Ranking this risk requires actual availability and booking data.

## Confidence Level

The questionnaire-to-report design is documented. Confidence in the commercial bet is low until pilot outcomes are available.

## Source material

- [doggio product requirements](https://github.com/ShadowOfCervobyl/doggio/blob/main/product/PRD.md)
- [doggio behaviour consult decision record](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/decisions/ADR-026-behaviour-consult-public-share.md)

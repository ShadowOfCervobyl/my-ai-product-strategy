# The Prototype Bet

## What I Built

Lab 1 includes an offline, scripted walkthrough of the owner journey described in DOG-28. Two fictional cases illustrate how the concern changes the report and trainer handoff. The documented flow starts when a Doggio+ owner fills out a behaviour questionnaire, gets a personalised report, and can follow a recommendation to book a verified force-free trainer.

## Tool Used

The lab walkthrough uses standalone HTML. Doggio’s documented implementation uses Next.js and retrieval-augmented generation (RAG). A deterministic function scores six behaviour dimensions. The model uses retrieved sources to explain flagged dimensions. Weak retrieval produces a partial report from deterministic scoring.

## Prototype Link

Open [the consult walkthrough](consult-demo.html) locally in a browser. Choose either concern, expand the trainer suggestion, then preview the booking request. All text is scripted and all slots are fictional.

On 3 December 2026, the public demo opened an owner dashboard with Listings, Bookings and Messages. Its banner identifies the data as samples that reset automatically. The landing page invites visitors to register for launch. [Try the owner demo](https://demo.doggio.cz/demo/start?persona=owner&returnHost=doggio.cz) · [Landing page](https://doggio.cz/)

The Doggio+ screen showed subscription benefits. I could not verify the DOG-28 questionnaire or report in that owner session. The evidence for the AI workflow comes from its [design record](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/decisions/ADR-026-behaviour-consult-public-share.md).

## AI Value Archetype

**Copilot.** The consult helps an owner interpret questionnaire results and choose a next step. The owner chooses whether to book and the trainer handles the professional assessment.

## The Bet in One Sentence

With the questionnaire and marketplace demo already built, doggio can now test whether a personalised behaviour report helps Czech dog owners choose a force-free trainer and complete a booking.

## Kill Criteria

The sources specify two rollout decisions. ADR-026 calls for targeted behaviour sources and a corpus-coverage check before enabling the consult. The PRD requires five active listings in the pilot city before owner acquisition spend. The latter applies to the whole marketplace.

**Proposed test for the AI report.** Randomly assign eligible questionnaire respondents to a generated or standard scored report. Give both groups the same verified-trainer recommendations and 15% booking offer. Compare completed paid bookings per assigned owner over the same follow-up period. The documented `booking_paid` event records payment authorisation. Link it to booking completion before counting an outcome.

**Proposed stop rule.** Keep the AI report if the extra completed bookings earn enough to cover the extra cost of generating and reviewing the reports. Before the pilot, divide the extra cost per participating owner by the contribution margin per completed booking to find the required increase in bookings per owner. Use the same observation window in both groups. If even the upper end of the pilot’s 95% confidence interval falls below break-even, stop. If the interval spans break-even, the result is inconclusive. The PRD's target of at least 50 completed paid bookings per month applies to the marketplace and cannot establish the consult's incremental effect.

[doggio product requirements](https://github.com/ShadowOfCervobyl/doggio/blob/main/product/PRD.md) · [Behaviour consult design](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/decisions/ADR-026-behaviour-consult-public-share.md) · [Analytics events](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/api-spec.md)

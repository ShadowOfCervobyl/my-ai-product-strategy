# Doggio’s data flywheel

Doggio is pre-launch. These scores assess the documented design of the Doggio+ consult and trainer handoff. A 1 means the loop has yet to be demonstrated, a 2 means the product captures a relevant signal, a 3 requires reuse across cases, a 4 requires measured improvement, and a 5 requires that improvement to persist.

| Loop | Score | Evidence available today | How the loop could improve the next case |
|---|---:|---|---|
| Correction | 1/5 | The AI helper accepts feedback. The consult records report completion. The reviewed sources establish no path from a trainer’s correction of a consult report to a revised report. | Let a trainer flag one unsupported claim, review its source, then replay the case before publishing the correction. |
| Preference | 2/5 | The design retains questionnaire answers and reports. The owner supplies context for the current consult. Repeat-use learning is unverified. | Ask returning owners whether their earlier concern still matters and whether the last referral fit. Test whether that improves the next referral. |
| Domain context | 2/5 | The consult connects behaviour concerns to trainer discovery and a booking offer. A payment authorisation alone cannot establish that the recommendation worked. | Link a completed session to a trainer assessment of fit, then evaluate future recommendations against those assessments. |
| Network | 1/5 | Sample trainer profiles demonstrate the marketplace workflow. Real local coverage and benefits to other owners remain unmeasured. | Track how often an owner finds a suitable open slot as verified providers join the same city. |

**Total: 6/20.** Correction and network tie for weakest. Prioritise correction because the team can test it with a trainer and a set of sample reports before recruiting a whole city. Track whether the same error recurs on a held-out case after a source update. [Consult decision record](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/decisions/ADR-026-behaviour-consult-public-share.md) · [API and analytics specification](https://github.com/ShadowOfCervobyl/doggio/blob/main/tech/api-spec.md)

## Encroachment threats

For this exercise, assign equal weight to four owner tasks: describing the concern, interpreting the report, finding a suitable verified trainer, and completing a booking. Percentages below count tasks exposed in each scenario. They are illustrative shares of this workflow. Revenue exposure is unknown. Once a pilot runs, estimate value at risk for each scenario from the contribution margin on completed bookings owners would move elsewhere, divided by total pilot booking contribution margin. The scenarios overlap, so adding their percentages would double-count tasks.

| Attacker | Entry point | Time to threat | Workflow exposed |
|---|---|---|---:|
| OpenAI, platform | An owner describes a concern in ChatGPT and gets an explanation before visiting Doggio. | Immediate substitute for intake and explanation. | 2/4, 50% |
| Dogo, vertical competitor | A questionnaire and personalised training plan address the owner’s original concern. A local referral would extend that offer. | The plan already exists. Referral timing is unknown. | 2/4 today, 50% |
| Google Maps, adjacent platform | Local discovery puts trainer profiles in front of owners. Booking integrations could take an additional step if local providers participate. | Discovery is available today. Czech trainer booking coverage is unverified. | 1/4, 25%, rising to 2/4 in the booking scenario |

**Competitive position.** On breadth of discovery and depth of trainer handoff, Doggio is narrowly focused on force-free care and designed for a deep handoff through booking. The public marketplace demo illustrates the booking step. The consult-to-booking handoff is documented in the design record. Its advantage depends on real trainer availability and evidence that owners find the right trainer. [Doggio demo and launch status](https://doggio.cz/) · [Dogo onboarding](https://onboarding.dogo.app/) · [Google Maps booking](https://support.google.com/maps/answer/9322362) · [Businesses in ChatGPT](https://openai.com/business/businesses-in-chatgpt/)

## 90-day attacker exercise

**Scenario:** OpenAI competes for the owner's first question. This is a hypothetical exercise.

- **Weeks 1–4.** Ship structured intake for common dog-owner concerns. Let owners flag an irrelevant explanation and regenerate it. This targets Doggio’s weak correction loop.
- **Weeks 5–8.** Show nearby trainers alongside the answer. Owners who already use the assistant can move directly from their question to a provider shortlist.
- **Weeks 9–12.** Save the owner’s preferences and ask whether the referral helped. If subsequent suggestions improve, owners have a reason to return.
- **Doggio’s defence.** Recruit pilot trainers to review referrals and identify mismatches. Feed reviewed corrections into the report and matching tests. Track trainer-confirmed fit and bookable local coverage before claiming a competitive advantage.

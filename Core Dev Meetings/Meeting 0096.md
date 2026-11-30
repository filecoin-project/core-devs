# Filecoin Core Devs 96 — Meeting Minutes

Meeting: Core Devs 96\
Facilitator: Core Devs host\
Date: November 25th, 2026\
Duration: Approximately 17 minutes

## 1. Agenda

The meeting covered:

- Governance status of FIPs in progress for NV30.
- FIP-0119: Increase Maximum Sector Lifetime to 10 Years.
- FIP-0121: Removal of Obsolete Actors (post-FIP-0118 cleanup).
- FIP-0122: Fault Fees by Weight.
- FIP-0123: Actor Type Indirection.
- FIP-0124: Removal of the Built-in Payment Channel Actor.
- NV30 network upgrade timeline and Calibnet scheduling.

The primary focus was confirming which FIPs can reach Last Call in time for the NV30 code freeze, and reviewing the proposed upgrade timeline.

NV30 is more urgent than a typical upgrade because sector lifetimes are ending for many storage providers. FIP-0119 is the main driver, and most current FIPs are complementary cleanups.

## 2. Governance Status Overview

| FIP         | Status                                          | NV30 scope                  |
| ----------- | ----------------------------------------------- | --------------------------- |
| FIP-0119    | Accepted                                        | In scope                    |
| FIP-0121    | Last Call, ending the first week of December    | In scope                    |
| FIP-0122    | Last Call, ending the first week of December    | In scope (could be dropped) |
| FIP-0123    | Draft, merged just before the meeting           | TBD                         |
| FIP-0124    | Drafted, pending a second FIP editor review     | TBD                         |
| Drop-slate  | No draft FIP                                    | Likely deferred             |

FIPs that do not reach Last Call by Friday, November 27 will not make the timeline for the code freeze.

## 3. FIP-0119: Increase Maximum Sector Lifetime to 10 Years

### Proposal Overview

FIP-0119 increases the maximum total sector lifetime from five to ten years for sectors using PoRep v1.1.

### Current Status

FIP-0119 has concluded the governance process and is now Accepted.

- No major issues were raised, and it moved through the standard process quickly.
- The Forest implementation is complete and ready for review.

### Decision

FIP-0119 is Accepted and in scope for NV30.

## 4. FIP-0121: Removal of Obsolete Actors

### Proposal Overview

FIP-0121 removes obsolete actors as a cleanup following FIP-0118. The need was identified during FIP-0118 implementation work.

### Discussion

It was noted that F081 was recently added to the FIP as an additional item slated for removal. This will be reflected in the meeting notes.

No other questions or concerns were raised.

### Decision

FIP-0121 remains in Last Call, ending the first week of December, and is in scope for NV30.

## 5. FIP-0122: Fault Fees by Weight

### Proposal Overview

After the Solstice split, the block leader receives only W1 × block rewards. Fault penalties are still sized on the full minted amount, overstating storage provider income by up to 2x at the 50% threshold.

FIP-0122 scales fault charges by W1. It is another cleanup following FIP-0118.

### Implementation Considerations

A question was raised about whether implementation feedback had been received for fitting the change into NV30.

- The change is a small effort.
- Implementation work has already started, as the FIP is in Last Call.
- FilOz has committed to completing the work before the end of the year.
- If the implementation is not complete in time, it will be dropped from NV30. The FIP will still proceed through the governance process and can be included in a later upgrade.

### Decision

FIP-0122 remains in Last Call, ending the first week of December. It is in scope for NV30 but could be dropped if implementation is not ready.

## 6. FIP-0123: Actor Type Indirection

### Proposal Overview

FIP-0123 was merged as a Draft just before the meeting.

Each actor would store a type name instead of its code CID. A single manifest linked to the state root would map type names to code. Code-only upgrades would then update the manifest rather than rewriting all ~8.5 million actors.

### Technical Considerations

The proposal was initially described as small, but was reassessed during the meeting as a Large item.

Concerns raised from the Forest side:

- Generating the code itself is straightforward, but reviewing it properly within roughly three weeks is difficult.
- The change has broad impact across implementations.
- Tooling would be affected, including CAR parsers, explorers, and other tools that need to support the new state tree version.

Feasibility was noted to depend on FilOz's capacity. FilOz has rated the proposal as important, prioritizing it over FIP-0124.

It was observed that there appears to be enough ambiguity and uncertainty that FIP-0123 may not fit in NV30.

### Decision

A PR will be opened to move FIP-0123 to Last Call, as the proposal has addressed its key considerations.

The FIP and its implementation are treated separately. If the implementation is not merged and reviewed by the cutoff, it will be dropped from NV30. Inclusion will be worked out in the implementation timeline.

## 7. FIP-0124: Removal of the Built-in Payment Channel Actor

### Proposal

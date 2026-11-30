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

### Proposal Overview

FIP-0124 follows the Payment Channel Actor discussion from Core Devs 95.

There are approximately 5,600 payment channel actors on-chain that have been unchanged for two years and together hold about 142 FIL. FIP-0124 removes the actor from the exec allow list.

### Current Status

FIP-0124 has been drafted but is not yet merged. It needs another FIP editor review, at least for formatting.

### Discussion

- The change is small in scope and could be included, but it is considered a nice-to-have from the implementers' perspective.
- A mild philosophical concern was raised about sweeping the small amount of FIL held in these actors, although governance can be flexible.
- The FIP discussion has previously addressed an objection that moving user funds amounts to surgery on user state.

### Decision

FIP-0124 will be held and will not be pushed to Last Call at this time.

Participants can raise flags if it becomes more important before the cutoff.

## 8. Other Candidates

### Drop-slate

This item is not expected to make NV30. It was likely out of scope from the start, and no draft FIP has been submitted.

### Decision

Drop-slate is expected to be deferred.

## 9. NV30 Network Upgrade Planning

### Scope Process

NV30 scope was defined at the previous meeting. This meeting served as a formality to ensure the in-scope FIPs reach Last Call.

Any in-scope FIP that has successfully completed review by the December 11 cutoff will be included. Items that are not ready by then will be deferred.

### Preliminary Timeline

FilOz has committed to the following timeline:

| Milestone                    | Target date                    |
| ---------------------------- | ------------------------------ |
| FIPs must reach Last Call    | Friday, November 27, 2026      |
| Scope cutoff / code freeze   | December 11, 2026              |
| Lotus Calibnet release       | Around December 13, 2026       |
| Calibnet upgrade             | Around January 4, 2027         |
| Final release                | Week following Calibnet        |
| Mainnet upgrade              | End of January 2027            |

The key constraint is avoiding Chinese New Year, which drives the push to ship FIP-0119 in January.

Most remaining flexibility in the schedule is after the holidays. FilOz will confirm its commitments, or any needed adjustments, at the next Filecoin Implementers call.

### Calibnet Scheduling Considerations

- The Calibnet upgrade date should be coordinated with the major Calibnet storage providers to ensure all of them are available to upgrade.
- This had already been flagged with the Zombax team: an early-January date means two weeks of holiday silence followed immediately by an upgrade.
- Moving the Calibnet upgrade earlier was suggested, with December 20 as the earliest realistic date. It was noted that work could be executed up to around December 18.
- A caution was raised against scheduling risky upgrades immediately before the holidays. The Watermelon upgrade was cited as precedent: shortly after its Calibnet upgrade, the network began losing power and needed two coordinated follow-up upgrades. Internally it was nicknamed the "Rotten Melon."
- If the schedule needs compressing, roughly one month between the Calibnet and mainnet upgrades should be sufficient. The priority is making sure participants are available at the start of January to upgrade.

### Decision

The preliminary timeline stands, pending confirmation at the next Implementers call.

There was agreement that no risky upgrades should be scheduled immediately before the holidays. The question of moving Calibnet earlier will be raised with implementers before the next call.

## 10. Decisions and Outcomes

1. FIP-0119 is Accepted and in scope for NV30.
2. FIP-0121 remains in Last Call, ending the first week of December, and is in scope for NV30. F081 has been added to the removal list.
3. FIP-0122 remains in Last Call, ending the first week of December. It is in scope for NV30 but may be dropped if implementation is not ready.
4. FIP-0123 will be moved to Last Call. NV30 inclusion depends on implementation and review by the December 11 cutoff.
5. FIP-0124 will be held and not moved to Last Call at this time.
6. Drop-slate is expected to be deferred, with no draft FIP submitted.
7. FIPs that miss the cutoff will be deferred from NV30 but continue through the governance process.
8. The scope cutoff for NV30 is December 11, 2026.
9. The preliminary timeline targets a Calibnet upgrade around January 4, 2027, and a mainnet upgrade by the end of January 2027, ahead of Chinese New Year.
10. No risky network upgrades will be scheduled immediately before the holidays.
11. Final timeline commitments will be confirmed at the next Filecoin Implementers call.

## 11. Action Items

| Action                                                                                    | Owner                     | Status      |
| ----------------------------------------------------------------------------------------- | ------------------------- | ----------- |
| Add F081 removal to the FIP-0121 notes                                                    | Core Devs host            | Pending     |
| Open a PR moving FIP-0123 to Last Call                                                    | Core Devs host            | Pending     |
| Confirm with FilOz the priority of FIP-0123 for NV30                                      | Core Devs host / FilOz    | Pending     |
| Complete and review FIP-0123 implementation, or defer from NV30                           | FilOz / Implementers      | Pending     |
| Complete FIP-0122 implementation before the cutoff                                        | FilOz                     | In progress |
| Review the FIP-0119 Forest implementation                                                 | Implementers              | Pending     |
| Complete a second FIP editor review of FIP-0124                                           | FIP editors               | Pending     |
| Raise moving the Calibnet upgrade earlier with implementers before the next call          | Core Devs host            | Pending     |
| Coordinate Calibnet upgrade availability with the major Calibnet storage providers        | Core Devs host / Zombax   | Pending     |
| Confirm NV30 timeline commitments or adjustments                                          | FilOz                     | Pending     |

## 12. Next Meeting and Community Participation

The next Filecoin Implementers call is expected next week, following its biweekly cadence. It will be used to confirm FilOz's timeline commitments and any adjustments.

Core Devs meetings will continue on their monthly cadence.

Community members and implementers are encouraged to contribute to the public planning discussion:

[NV30 Network Upgrade Planning — GitHub](https://github.com/filecoin-project/core-devs/discussions/221)

The priority before the next Core Devs meeting is landing in-scope FIPs by the December 11 cutoff and confirming the Calibnet upgrade schedule.

Prepared from the November 25, 2026 meeting transcript, following the Core Devs 95 minutes format. Pending items reflect discussion follow-ups, not formally assigned commitments unless stated during the meeting.

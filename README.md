# SkillBond

An Intelligent Contract on GenLayer for staking your own GEN on your own word. A promiser locks GEN on a public promise — a statement, the evidence that would prove it, and a deadline — and an AI validator jury later judges the hash-bound evidence against the requirements the promiser wrote. There is no counterparty: the only money at risk is the promiser's own stake, and the only judge is the jury.

Source: `SkillBond.py` in this repository (sha256 6e3975d8c4373cb852d76272743de9c498f4fea7e146b2bfa5e89d9eabce9fed)

| Deployment (Studionet) | Address |
|---|---|
| Production | [`0x7663c1750c28058B64e3711Fad73631e32778E41`](https://explorer-studio.genlayer.com/address/0x7663c1750c28058B64e3711Fad73631e32778E41) |
| Proof twin (shortened timing) | [`0x376eAe463Ab02F04d3388b461155E033fEbf9f78`](https://explorer-studio.genlayer.com/address/0x376eAe463Ab02F04d3388b461155E033fEbf9f78) |

Production deploy transaction: `0x1a95e6b6dfc54c11e1663899ac15e3be9c9bfb92015a47ab99e55a67524eea15`.
The treasury is fixed by the constructor at deployment. Production timing defaults are a 1-day minimum term, a 3-day filing window after the deadline, and a 30-day judgment timeout; the constructor can set shorter timing values for a test deployment without changing those defaults.

## How a bond flows

1. **Create.** Anyone posts a bond: a statement in plain words ("publish the suite results by Friday"), the requirements text naming exactly what evidence counts, a deadline (term from 1 day to 365 days), and a stake of at least 0.001 GEN. The terms are committed at creation and can never be edited — the promise you are judged on is the promise you made.
2. **File evidence.** Only the promiser can file evidence for their bond: 1 to 4 items, each a URL plus its SHA-256, with a short note, any time up to the file deadline (the deadline plus 3 days). Filing moves the bond to **AWAITING_JUDGMENT** and fixes its judgment deadline at the filing close plus the constructor-set judgment timeout (30 days by default). Re-filing evidence does not move that deadline.
3. **Jury.** After the deadline, anyone can call `assess_bond`. The jury fetches each evidence item, hashes the raw bytes and compares them to the committed SHA-256 before reading anything — a mismatch or a failed fetch is recorded as an evidence failure, never a verdict. A malformed jury result is also recorded on the bond (`jury_fails`, capped at 3, with first and last failure times) and returned as `JURY_MALFORMED` status. The verdict settles under strict equality consensus: MET with reason PROMISE_PROVEN, or NOT_MET with reason REQUIREMENTS_NOT_MET. The jury judges the evidence against the promiser's own requirements text, and no amounts ever pass through it. If no verdict has settled by the fixed judgment deadline — including repeated malformed results or consensus not being reached — anyone can call `recover_stale_bond`. Recovery settles the bond exactly once as **SETTLED_RECOVERED / JUDGMENT_TIMEOUT** and changes neither the kept nor missed counter. Bounded stall settlement: with fewer than three recorded malformed results the full stake returns to the promiser; at the three-failure cap, half the stake (floor) returns to the promiser and the remainder goes to the pool, so repeatedly stalling judgment is not a full-refund exit.
4. **Settle.** MET credits the full stake back to the promiser's pot — no fee — and raises their public kept counter. NOT_MET opens a 1-day appeal window; once it passes, anyone calls `finalize_slash` and the stake moves to the community pool, raising the missed counter.
5. **Appeal.** A promiser who disagrees with a NOT_MET verdict gets one blind appeal: post an appeal bond of max(0.0001 GEN, 1% of the stake) inside the appeal window, and `assess_appeal` re-runs the jury on the identical committed inputs — the appeal jury never sees the first verdict. If the appeal overturns, the stake returns in full and the appeal bond is refunded. If it stands, the stake and the appeal bond both go to the pool. An appeal that nobody assesses for 7 days can be settled by anyone through `resolve_stale_appeal`.
6. **The pool.** Slashed stakes accumulate in the pool. The contract owner can move pool funds out with `withdraw_pool`, and they are credited to exactly one place: the treasury's pot. The treasury address is set at deployment, no method can change it, and `withdraw_pool` takes no destination address at all.
7. **Withdraw.** Pots pay out pull-style through a per-emission queue. `claim_payout` drains the current pot into one new emission record `{id, payee, amt, since, state}` and returns that record as JSON; a prior pending emission never blocks claiming newer claimable funds. `confirm_withdrawal(emission_id)` is that emission payee's attestation that it landed and closes only that emission. Because the contract cannot observe whether a specific emitted transfer landed, `restore_pending(emission_id)` never re-credits it and `write_off_pending(emission_id)` never erases it: both reject with `EMISSION_IRREVERSIBLE`, and nobody — including the admin — can act on another payee's emission (`NOT_PAYEE`). Aggregate contract balance is never used to decide a specific transfer's outcome, so in a mixed-success case one recipient cannot restore and claim the same emission again, another recipient's unpaid emission remains preserved, and that recipient can still claim newer funds as a separate emission.

## If evidence fails

Evidence that cannot be fetched or fails its hash check produces no verdict and moves no money. The failure is recorded on the bond, the promiser can re-file corrected evidence within 3 days of the first failure, and a bond gets at most 2 lost rounds before it settles as slashed. Evidence-lost re-filing can extend the filing window, but it never extends the fixed judgment deadline. A promiser who never files evidence at all is settled by `finalize_unfiled` once the file deadline passes — an unproven promise counts as a missed one. Every state a bond can sit in has an exit that does not depend on the jury answering.

## Reputation

Every promiser carries a public record, readable through `get_promiser`: bonds kept, bonds missed, bonds active, and the exact wei staked, kept and slashed over their history. The record is written by settlements, not by self-report.

## Reading the contract

All state is public and readable without a wallet. Views (8): `get_bond`, `get_promiser`, `get_claimable`, `get_pending` (aggregate amount/count/earliest queued time), `get_emission(emission_id)`, `list_emissions(address)`, `get_pool`, `get_overview`. The overview reports the bond count, kept, slashed and recovered totals, the judgment timeout, and the accounted totals — locked in bonds (`lockw`), appeal bonds held (`bondw`), the pool (`poolw`), claimable (`tcw`), and in transit (`tpw`) — next to the raw contract balance, so anyone can check that the balance covers everything the contract owes.

Write methods (17): `create_bond`, `file_evidence`, `assess_bond`, `finalize_slash`, `appeal_bond`, `assess_appeal`, `finalize_unfiled`, `finalize_evidence_lost`, `recover_stale_bond`, `resolve_stale_appeal`, `withdraw_pool`, `claim_payout`, `confirm_withdrawal`, `restore_pending`, `write_off_pending`, `transfer_ownership`, `accept_ownership`.

Every rejected call raises a named error (for example `BAD_DEADLINE`, `BOND_NOT_FOUND`, `EMISSION_NOT_FOUND`, `ALREADY_CONFIRMED`, `EMISSION_IRREVERSIBLE`, `NOT_PAYEE`, `TOO_EARLY`, `INSUFFICIENT_POOL`) and changes no state and moves no funds.

## Verification

- Offline test suite (`tests/test_pure.py`, stubbed GenVM): **63/63 passing** — every gate and error code, settlement arithmetic for the MET, slash, appeal-overturn and appeal-stands branches, capped malformed-jury recording, judgment-timeout recovery exactly once with full-refund and split stall settlement, the evidence-lost cap with an immutable judgment deadline, the per-emission withdrawal queue, and transfer-specific withdrawal safety including the mixed-success case where one emission lands, another does not, and newer funds claim as a separate emission. Fund conservation is asserted after every scenario.
- Live proof twin on Studionet ([`0x376eAe463Ab02F04d3388b461155E033fEbf9f78`](https://explorer-studio.genlayer.com/address/0x376eAe463Ab02F04d3388b461155E033fEbf9f78)): **ALL PASS** — judgment-timeout recovery for both bonds, a second recovery rejected with `BAD_STATE`, restore and write-off rejected with `EMISSION_IRREVERSIBLE`, an admin attempt on another payee's emission rejected with `NOT_PAYEE`, and the mixed-success queue case: a confirmed recipient could not claim again, while the other recipient's old and new emissions queued separately and confirming the old one left the new one pending. Fund conservation held.
- `PROOF.md` records the Studionet deployments and live proof for this source.

One plain limitation, stated up front: the jury judges the fetched evidence against the requirements as written — it cannot prove a document is genuine, and vague requirements make for vague verdicts. That is why the evidence is hash-committed in public before the deadline and why the requirements text is part of the promise itself.

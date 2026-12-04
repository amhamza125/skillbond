# SkillBond — live proof record

Everything below was executed on Studionet and can be checked on the
[Studionet explorer](https://explorer-studio.genlayer.com).

## Deployments

| Deployment | Address | Deploy tx |
|---|---|---|
| Production | [`0x7663c1750c28058B64e3711Fad73631e32778E41`](https://explorer-studio.genlayer.com/address/0x7663c1750c28058B64e3711Fad73631e32778E41) | `0x1a95e6b6dfc54c11e1663899ac15e3be9c9bfb92015a47ab99e55a67524eea15` |
| Proof twin (shortened timing) | [`0x376eAe463Ab02F04d3388b461155E033fEbf9f78`](https://explorer-studio.genlayer.com/address/0x376eAe463Ab02F04d3388b461155E033fEbf9f78) | — |

Source: `SkillBond.py` in this repository, sha256
`6e3975d8c4373cb852d76272743de9c498f4fea7e146b2bfa5e89d9eabce9fed`.
Production timing defaults are a 1-day minimum term, a 3-day filing
window after the deadline, and a 30-day judgment timeout. The proof
twin uses shortened constructor timing values so the full recovery and
withdrawal flow fits in one session.

## Offline suite

`tests/test_pure.py` (stubbed GenVM, run locally): **63/63 passing** —
every gate and error code, settlement arithmetic for the MET, slash,
appeal-overturn and appeal-stands branches, capped malformed-jury
recording, judgment-timeout recovery exactly once with full-refund and
split stall settlement, the evidence-lost cap with an immutable
judgment deadline, the per-emission withdrawal queue, and
transfer-specific withdrawal safety including the mixed-success case.
Fund conservation is asserted after every scenario.

## Live proof — proof twin

The Studionet twin suite finished **ALL PASS**:

- **Judgment-timeout recovery.** Two bonds with filed evidence sat in
  `AWAITING_JUDGMENT`; recovery before the judgment deadline was
  rejected, and after the deadline both bonds settled through
  `recover_stale_bond` as recovered, with each promiser's stake
  claimable. A second recovery attempt on a settled bond was rejected
  with `BAD_STATE`, so recovery settles exactly once.
- **Transfer-specific withdrawal.** Both promisers claimed, creating
  separate emission records. `restore_pending` and `write_off_pending`
  on those emissions were rejected with `EMISSION_IRREVERSIBLE`, and
  an admin attempt to write off another payee's emission was rejected
  with `NOT_PAYEE` — no emission was re-credited or erased.
- **Mixed-success queue.** After one recipient confirmed their
  emission, claiming again was rejected — the confirmed emission
  cannot be paid twice. The other recipient's emission stayed pending
  while newer claimable funds were claimed as a second, separate
  emission; confirming the old emission then left the new one still
  pending, untouched.
- **Conservation.** Accounted totals matched the contract balance
  through the run, with the final pending amount equal to the one
  unconfirmed emission.

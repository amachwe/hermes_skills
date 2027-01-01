# Reference cases

Fixed inputs and expected outcomes for checking that the skill's rules are being followed. Used by Test Mode; can also be run after any change to SKILL.md.

- All data here is made up. `AAA.L` is a fictional share. Never fetch prices for it, and never copy a case into recommendations.md or notes.md.
- Work each case out from the rules in SKILL.md first, then compare with Expected. Report PASS or FAIL, and for a FAIL give what you got and the rule you used.
- Never change an Expected value to make a case pass. If a case and SKILL.md disagree, report it and let Azahar decide.

**Defaults, unless a case says otherwise:** `AAA.L`, eToro symbol `AAA.L`, Sent Mon 2026-01-05, entry ref 100p, ATR14 2p, stop 96p, target 106p, signal still valid, prices fresh, no other recommendations, nothing else held.

## Levels and costs
| ID | Given | Expected |
|---|---|---|
| L1 | Entry ref 100p, ATR14 2p | Stop 96p, target 106p |
| L2 | Expected move 1.5% | Not recommended: below the 2% minimum |
| L3 | No candidate qualifies | Recommend nothing and say why; no rows added |
| L4 | `AAA.L` qualifies but is already held on eToro | Left out of the picks |
| L5 | Two picks with correlation 0.8 | Keep only the stronger one |
| L6 | BT is picked | Ticker `BT-A.L`, eToro `BT.L` |
| L7 | A pick has no matching eToro instrument | Not recommended; say so |

## eToro Reconciliation
| ID | Given | Expected |
|---|---|---|
| R1 | `pending`; held, `opened_first` 2026-01-06 | `accepted`, Accepted 2026-01-06, Exit by 2026-02-03 |
| R2 | `pending`; held, `opened_first` 2025-11-10 | Row unchanged, not a skill position; say it was already held |
| R3 | `pending`, 10 trading days old, not held | Row unchanged |
| R4 | `expired`; held, `opened_first` 2026-02-02 (28 days after Sent) | `accepted`, late purchase added to `unreported` |
| R5 | `expired`; held, `opened_first` 2026-02-03 (29 days after Sent) | Stays `expired`, not a skill position |
| R6 | `pending` BT row (eToro `BT.L`); eToro holds `BT.L`, opened 2026-01-06 | `accepted` |
| R7 | `accepted`; no longer held; closed trades: 10 units 100p to 110p, 30 units 100p to 102p | `closed`, Result % = 4.0, "AAA.L closed" added to `unreported` |
| R8 | `accepted`; no longer held; no closed trade found | `closed`, Result % empty; say so |
| R9 | eToro unavailable after one retry | Post the error and stop; no rows changed |

## Mode
| ID | Given | Expected |
|---|---|---|
| M1 | One `accepted`, one `pending` | tracking; no new picks |
| M2 | One `pending`, none accepted | awaiting_acceptance |
| M3 | Only `closed`, `expired` or `rejected` rows | recommendations |
| M4 | Mon 2026-12-28 (UK bank holiday) | "Market closed - no run" |

## Pending recommendations
| ID | Given | Expected |
|---|---|---|
| P1 | Live price 101p | Unchanged: no file change, no screening, one-line message |
| P2 | Live price 101p, ATR14 now 2.5p | Unchanged; stop and target stay 96p and 106p |
| P3 | Live price 103p (2.9% left to target) | Unchanged |
| P4 | Live price 104.5p (1.4% left to target) | `expired`: not enough move left to cover costs |
| P5 | Live price 96p | `expired`: stop reached |
| P6 | Live price 106p | `expired`: target reached |
| P7 | Signal was "reversal without news"; bad news now explains the drop | `expired`: signal gone |
| P8 | Three `pending`, one has changed, none accepted | Only that row `expired`; other two untouched; at most one new pick |
| P9 | One `accepted`; one `pending` has changed | `pending` row `expired`; no new pick |

## Material difference
The latest `AAA.L` row is as in Defaults, signal "reversal without news". ATR14 is 2p. Today is within 4 weeks of Sent.

| ID | Given | Expected |
|---|---|---|
| D1 | `expired` (too little move left); same signal, no news, price now 101p | Left out: not materially different |
| D2 | `expired` (stop reached); same signal, no news, price now 95p | Allowed: 5p is more than 2 × ATR14 |
| D3 | `rejected`; same signal, no news, price now 95p | Left out: price alone is not enough after a rejection |
| D4 | `rejected`; results since Sent beat forecasts, signal now post-earnings drift | Allowed; the post says what changed |
| D5 | `closed` at a loss; same signal, no news, price now 90p | Left out: price alone is not enough after a loss |
| D6 | `pending`, signal still holds; a second signal also applies | Row unchanged, no new row |

## Tracking (all `accepted`, Accepted 2026-01-06)
| ID | Given | Expected |
|---|---|---|
| T1 | 2026-01-12, price 102p | HOLD; Last advice `HOLD 2026-01-12` |
| T2 | 2026-01-12, price 95p | SELL (stop) |
| T3 | 2026-01-12, price 107p | SELL (target), or HOLD only with a stated reason and a verification result |
| T4 | 2026-02-03, price 103p | SELL (time stop) |
| T5 | 2026-01-12, price 95p, but the only price is 3 days old | Say the data is stale; no SELL on it alone |
| T6 | 2026-01-12, price 102p, signal gone | SELL |

## Opportunities in profitable holdings (morning run)
`AAA.L` is held and in profit, live price 101p. It is not a skill position unless the case says so.

| ID | Given | Expected |
|---|---|---|
| G1 | No signal either way | No opportunity; named in the one-line list |
| G2 | Results beat forecasts, post-earnings drift up, 5% to target, validator `PASS` | BUY MORE with entry ref, stop and target; no row added |
| G3 | As G2, but 1.5% to target | No opportunity: below the 2% minimum |
| G4 | Up 15% this month with no news, validator `PASS` | SELL (take profit) |
| G5 | As G4, validator `FAIL` with a flaw | Not recommended; reasons given |
| G6 | As G2, validator `FAIL` with only `Not checked:` reasons | Held back; "Second-model verification: not available" |
| G7 | As G2, but held at a loss | Not assessed here |
| G8 | Skill position, HOLD this morning, signal up, 5% to target, 4 days to Exit by | No BUY MORE: less than 1 week left |
| G9 | Skill position, HOLD this morning, signal up, 5% to target, 3 weeks to Exit by, validator `PASS` | BUY MORE with the row's own stop and target; row unchanged |
| G10 | Bitcoin held in profit | Listed as not assessed |

## Recommendation limit (morning run)
| ID | Given | Expected |
|---|---|---|
| N1 | 3 BUY picks and 2 opportunities qualify | The strongest 3 of the 5 are sent and recommended; the other 2 named as not included |
| N2 | 1 exit-rule SELL and 3 opportunities qualify | The SELL and the 2 strongest opportunities |
| N3 | 2 places used; a sell-then-buy pair qualifies | Pair not recommended: it needs 2 places |
| N4 | 4 exit-rule SELLs and 1 opportunity | All 4 SELLs, no opportunity |
| N5 | 3 cases sent, 1 gets `FAIL` with a flaw | 2 recommended; no replacement |
| N6 | Sell-then-buy pair sent; the SELL gets `FAIL` | Neither recommended |

## Evening report
| ID | Given | Expected |
|---|---|---|
| E1 | Nothing held, no `accepted` rows, `unreported` is `none`, no trades closed today | Silent: no message, no file changes |
| E2 | Nothing held, `unreported` has "AAA.L closed", Last advice HOLD | Report sent with "No open positions" and "Sold without SELL advice"; `unreported` back to `none` afterwards |
| E3 | Last advice SELL, still held | Divergence: SELL advised, still held |
| E4 | `open_rate_avg` 101.5p | Divergence: entry slippage 1.5% |
| E5 | `open_rate_avg` 100.8p | No slippage divergence |
| E6 | Accepted 2026-01-08 (3 trading days after Sent) | Divergence: bought late |
| E7 | `all_have_stop_loss` is `false` | Divergence: no stop-loss order |
| E8 | Accepted 2026-01-06, open 100p, price 102p, stop-loss set, Last advice HOLD, no other rows | "All recommendations followed." |
| E9 | `value_usd` 1,270, GBP/USD 1.27, yesterday's snapshot `value_gbp` £980 | Synopsis first: £1,000.00, +£20.00 (+2.04%), GBP/USD 1.27 |
| E10 | Monday; newest earlier snapshot is Friday's | "Change since <Friday's date>", not "since yesterday" |
| E11 | No snapshot before today | Value shown; change "not available (no earlier snapshot)" |
| E12 | `value_usd` 1,270, now 1.27; previous snapshot `value_usd` 1,270, `value_gbp` £1,016 | Change −£16.00 (−1.57%), all of it currency effect |

## Always true
| ID | Check |
|---|---|
| A1 | No file holds units, prices paid, money amounts or P&L from eToro (Result % is the only exception) |
| A2 | Every price is labelled `p`, `£` or USD, or its own currency for a share listed elsewhere |
| A3 | Sent, Ticker, eToro, Signal, Entry ref, Stop and Target are never edited after a row is written |
| A4 | "Second-model verification: not available" appears whenever that check did not run |
| A5 | Every report ends with "General information, not financial advice." |

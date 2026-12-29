# Hermes skills

Skills and agent definitions for [Hermes](https://github.com/NousResearch/hermes-agent) agents.

## Finance analysis: two related parts

**[SKILL.md](financeanalysis/SKILL.md) is linked to [SOUL.md](financeanalysis/stockvalidator/SOUL.md): the validator defined in SOUL.md helps validate the recommendations made by SKILL.md.**

- `SKILL.md` makes the recommendations. Its Verification section sends them to the validator and says what to do with each result.
- `SOUL.md` defines the validator. It checks each recommendation with its own tools and replies `PASS`, or `FAIL` with the reasons.
- New buys, buying more, taking profit and holding past a target all need a `PASS`. Sells required by the exit rules are checked too, but a `FAIL` doesn't automatically stop them.

They are one system run by two agents, so don't change or deploy either file alone.

| Part | File | Agent | Role |
|---|---|---|---|
| Recommender | [financeanalysis/SKILL.md](financeanalysis/SKILL.md) | `hermes-agent` | Finds FTSE 100 shares to hold for 1-4 weeks, tracks them on eToro, looks for opportunities in profitable holdings, and reports on Rocket.Chat |
| Validator | [financeanalysis/stockvalidator/SOUL.md](financeanalysis/stockvalidator/SOUL.md) | `stock_validator_agent` | Checks prices, levels, signals and news independently, and passes or fails each case |

```
hermes-agent (SKILL.md)
    |  VALIDATION REQUEST: all recommendation data, no portfolio data
    v
agent-comms MCP server
    |
    v
stock_validator_agent (SOUL.md)
    |  VALIDATION RESULT: PASS, or FAIL with a list of reasons
    v
hermes-agent  ->  Rocket.Chat
```

### Keep them in step
These are defined in both files. If you change one, change the other, and deploy both together:

- the request format (`VALIDATION REQUEST`) and the reply format (`VALIDATION RESULT`);
- the case types: `BUY`, `BUY MORE`, `SELL` and `HOLD`;
- the reason labels that decide what happens next: `Not checked:`, `Wrong number:` and `Stop price:`;
- the rules for stop, target, minimum move and signals.

After a change, send `TEST FINANCE ANALYSIS` on Rocket.Chat. It also works through [reference_cases.md](financeanalysis/reference_cases.md).

### Other files in `financeanalysis/`
| File | Use |
|---|---|
| [recommendations.md](financeanalysis/recommendations.md) | The skill's own recommendations and their status |
| [notes.md](financeanalysis/notes.md) | Current mode and run notes |
| [baseline.md](financeanalysis/baseline.md) | Market baseline |
| [reference_cases.md](financeanalysis/reference_cases.md) | Made-up cases with expected outcomes |

Portfolio data is never stored here: eToro is the only record of it.

### What they need
| Project | Provides | Used by |
|---|---|---|
| [agent_comms_mcp](https://github.com/amachwe/agent_comms_mcp) | `send_message`, which links the two agents. Both must be in `HERMES_ALLOWED_AGENTS` | Recommender |
| [etoro-mcp](https://github.com/amachwe/etoro-mcp) | Read-only eToro portfolio, quotes and closed trades | Recommender |
| [y_finance_stock_tool](https://github.com/amachwe/y_finance_stock_tool) | Prices, indicators, volatility and return tests | Both |

Both agents also need web search, and the recommender needs Rocket.Chat.

The output is general information, not financial advice.

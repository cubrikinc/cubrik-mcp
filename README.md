# cubrik for Claude

Use your cubrik account from Claude: backtest trading ideas on historical candles, read your
portfolio, results and Analytics, browse the Library's ready-made agents, and run agents that
watch markets and tell you what they see.

This is the version listed in Claude's plugin directory. **It places no orders, prepares none and
moves no money**: it has no order tools, and the agents it creates, changes, tests and starts only
watch, report and alert. Trading — placing or closing orders, starting an agent that trades,
copying a Library agent, applying Analytics advice to an agent — is done in cubrik itself.

```
https://mcp.cubrik.ai/claude/mcp
```

Sign in with your cubrik account (OAuth) the first time Claude calls it; there is no key to copy.
It asks for two permissions, which you can narrow on the sign-in screen: read the account, and
manage agents. It never asks for the trading permission. Using cubrik from an AI app comes with
cubrik's Intermediate plan and every plan above it.

## Install

Install **cubrik** from Claude's plugin directory, or add the address above as a connector:
Settings → Connectors → Add custom connector.

## What it can do

| Area | Tools |
|---|---|
| Account and portfolio | `get_account`, `list_platforms`, `get_portfolio`, `get_trade_history`, `get_trading_results`, `connect_platform` (the link to connect a platform in cubrik) |
| Agents that watch | `list_agents`, `get_agent`, `get_agent_runs`, `list_agent_templates`, `create_agent`, `update_agent`, `test_agent`, `start_watch_agent`, `pause_agent`, `pause_all_agents`, `delete_agent` |
| Backtests (simulated) | `run_backtest`, `get_backtest`, `check_rules_now` |
| Library | `search_library`, `get_library_agent` |
| Analytics | `get_analysis`, `get_advice` |
| Markets | `get_price`, `get_candles`, `list_instruments`, `get_news`, `get_economic_calendar`, `get_market_overview` |
| Notifications and runs | `list_notifications`, `mark_notifications_read`, `get_conversation` |
| Skills | `list_skills`, `get_skill`, `save_skill`, `delete_skill` |

An agent made here is always one that watches: `create_agent` and `update_agent` have no field
that would let it trade, and `update_agent`, `test_agent` and `start_watch_agent` refuse an agent
that may trade (one made in cubrik): such an agent can only be paused or deleted from Claude.
Reading balances, positions and trade history from the platforms connected in cubrik is all this
version does with them.

In Claude, backtests, agents, the portfolio, the Library and Analytics appear as interactive cards.
Prompts: `daily_brief`, `new_agent`, `backtest_idea`, `weekly_review`, `emergency_stop`.

## What it costs

- Backtests cost no credits. Testing an agent (`test_agent`) is free, twenty tests a day.
- Each run of a started agent uses credits from your cubrik account: the plan's monthly credits
  and any you bought in cubrik. `create_agent` and `start_watch_agent` say how many a run uses.
- When the credits are used up, an agent's runs stop until the plan's credits renew or you buy
  more in cubrik. Nothing is bought or charged on its own, and an agent makes no run until it is
  started.

## Skills

| Skill | What it does |
|---|---|
| cubrik-setup | First steps: the account, the plan, connecting a platform in cubrik |
| cubrik-agent-builder | An idea → questions → backtest → a paused agent that watches → started on your word |
| cubrik-backtesting | Rules written right, simulated, and read honestly |
| cubrik-portfolio-check | Balances, positions, agents and what is coming up |
| cubrik-performance-review | Results and Analytics advice, explained with their numbers |
| cubrik-library | Find and compare ready-made agents |
| cubrik-skill-author | Write and save your own cubrik skills |

## Safety

- No tool places, changes, closes or prepares an order, and none moves money into or out of any
  account.
- Agents started from Claude only watch, report and alert; they never act on a platform.
- Your platform keys stay with cubrik; Claude gets a cubrik token for what you allowed.
- Disconnect at any time: cubrik → Settings → AI apps.

cubrik is software that runs strategies you define; it does not give investment advice. Backtests
are simulations on past prices and do not predict future results.

[Privacy](https://cubrik.ai/en/legal/privacy) · [Terms](https://cubrik.ai/en/legal/terms) · help@cubrik.ai

Security reports: security@cubrik.ai. Please do not open a public issue for a vulnerability; we answer
within three working days.

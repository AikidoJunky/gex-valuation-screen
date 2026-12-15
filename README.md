# gex-valuation-screen

A Claude skill that screens stocks on [Geeks of Finance](https://dashboard.geeksoffinance.com). It does three things:

1. Collects every **Strongly Positive GEX** stock from one of your saved screeners.
2. Looks each one up on **Stocks > Valuation** and keeps those rated **Fairly Valued** or **Undervalued** (any degree).
3. Drops stocks whose evaluation is **Value Trap Risk** or **Overpriced Risk**, and flags other evaluations that may be negative so you can review them.

It reports plain ticker lists grouped by valuation rating.

## Requirements

- A Geeks of Finance account with dashboard access. You must already be signed in to it in Chrome.
- Claude with the **Claude in Chrome** extension, so Claude can work in your browser tab.
- Two saved screeners on the Geeks of Finance Screener page, named exactly:
  - `PCS screener` (the default)
  - `PMCC Screener`

  Each screener needs to show the GEX column. You choose the filters. The skill never changes them.

## Setup notes

- **Browser tool names.** SKILL.md refers to the Chrome tools as `mcp__claude-device__chrome_*` (for example `mcp__claude-device__chrome_browser_batch`). In your Claude they may have a different prefix, such as `mcp__claude-in-chrome__*`. Claude usually works this out, but if it can't find the tools, edit the names in SKILL.md to match yours.
- **Screen positions.** The coordinates in SKILL.md were measured in a 1439x840 viewport. The skill tells Claude to confirm each position from a screenshot, so other window sizes should still work.
- **Different screener names.** If your saved screeners have other names, change the names in the "Option: which screener" and Part 1 sections of SKILL.md.

## Install

The skill is the `gex-valuation-screen` folder, which holds `SKILL.md`.

**Claude Code:** copy the `gex-valuation-screen` folder into `~/.claude/skills/` (or into your project's `.claude/skills/`).

**Claude apps (claude.ai, desktop):** download [`gex-valuation-screen.skill`](gex-valuation-screen.skill) from this repo and upload it as a skill in Claude's settings (if your plan and organization allow custom skills). It is a zip of the `gex-valuation-screen` folder.

## Use

- `/gex-valuation-screen` runs it on the PCS screener.
- `/gex-valuation-screen PMCC` runs it on the PMCC Screener.
- You can also ask in words, such as "run the GEX screen on PMCC".

A run of about 100 symbols takes roughly 25 browser batches.

## Disclaimer

This is a screening aid, not investment advice. Check each stock yourself before trading. The skill reads only what the Geeks of Finance page shows and does not call the site's API. It is not affiliated with or endorsed by Geeks of Finance.

## License

MIT. See [LICENSE](LICENSE).

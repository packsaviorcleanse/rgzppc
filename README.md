> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="preview.png" alt="Oddly" width="600">
</p>

# Oddly

Find odd-lot tender offers before they close.

## What It Does

Oddly scans SEC EDGAR filings for tender offers that include odd-lot provisions. These are buyback offers where shareholders holding 99 shares or fewer get accepted first at a fixed price — no proration, no partial fills.

A typical result looks like this:

```
Symbol:         GBCS
Company:        Selectis Health Inc.
Filing:         SC TO-T (2026-07-15)

Tender Price:   $5.75
Market Price:   $5.30
Premium:        +8.5%

Max Shares:     99 (odd-lot)
Cost:           $524.70
Expected:       $44.55 profit

Verdict:        REJECTED — premium below 10% minimum
```

Most filings get rejected. The tool runs 11 verification gates. Either a filing has an odd-lot provision or it doesn't. Either the premium clears your threshold or it doesn't. There's no guesswork.

## Why It Exists

SEC Rule 14d-10(f) lets tender offers prioritize holders of 99 shares or fewer. A fund managing billions can't work with a 99-share allocation. The rule was written to protect small shareholders — and it accidentally created a structural asymmetry that only retail investors can exploit.

Oddly handles the discovery. Claude Code does the analysis. You make the call.

## When a Signal Passes All Gates

The skill presents the opportunity. Then it's your move:

1. Open your brokerage (Fidelity, Schwab, Vanguard, IBKR, E\*TRADE — any broker that supports corporate actions). Buy the shares like you would any normal stock. You can buy 1 to 99 shares. 99 maximizes profit. Fewer still qualifies.

2. Record the position: `oddly buy SYM price shares tender_price --deadline YYYY-MM-DD`

3. After buying, find the tender offer in your broker's Corporate Actions section. If it doesn't show up within a few days, call your broker and say "I hold shares of X. There is an active tender offer at $Y. I want to participate." Brokers are required to process this.

4. Your shares are sold at the tender price when the offer closes. Record the exit: `oddly sell SYM exit_price --reason tendered`

No special accounts. No special platforms. These are regular stocks, and the tender is a corporate action handled by your existing broker.

## Claude Code Skill

Type `/oddly` to run the full pipeline. The skill checks your configuration, scans EDGAR, downloads each filing, applies all 11 gates, and presents a verdict with quotes from the filing text. If a filing passes every gate, the skill walks you through exactly what to do — how many shares to buy, where, and how to tender them.

## Install

```bash
git clone https://github.com/KorroAi/oddly.git
cd oddly
pip install -e .
oddly setup
```

Python 3.10+. No API keys required.

## Commands

```
oddly scan          Scan EDGAR for tender offers and spin-offs
oddly setup         Configure capital and minimum premium
oddly portfolio     View positions and deadlines
oddly analyze SYM   Open the SEC filing for a ticker
oddly buy ...       Record a position
oddly sell ...      Close a position
```

## 11 Verification Gates

Gates run in sequence. Any failure stops the evaluation.

| Gate | Check |
|------|-------|
| G0 | Filing still active? |
| G1 | Odd-lot provision explicitly stated? |
| G2 | 100% cash consideration? |
| G3 | Affordable with 50% of capital? |
| G4 | Premium above 10%? |
| G5 | Deadline within 60 days? |
| G6 | NYSE or NASDAQ listed? |
| G7 | Two specific failure scenarios identified? |
| G8 | Tender price confirmed from filing text? |
| G9 | No red flags (insider selling, lawsuits)? |
| G10 | Explainable in two sentences? |

## Research Paper

[PAPER.pdf](PAPER.pdf) documents the regulatory basis, academic literature, methodology, and a 30-trade backtest of closed-end fund tender arbitrage (2024-2026). Also available as [Markdown](PAPER.md).

## Backtest

```bash
python -m oddly.backtest
```

30 trades, 27 with live yfinance data. Results saved to `oddly/.backtests/`.

## Files

```
oddly/
  oddly/
    sec_filings.py    EDGAR client, filing parser
    config.py          Configuration, portfolio tracking
    cli.py             Command-line interface
    backtest.py        Backtest engine
  SKILL.md             Claude Code skill
  PAPER.pdf            Research paper
```

## License

GNU AGPL-3.0. See [LICENSE](LICENSE). Personal use permitted. Commercial proprietary use prohibited.

## Contact

[contact.korro@gmail.com](mailto:contact.korro@gmail.com)

---

<p align="center">
  <b>Built by <a href="https://korrocorp.com">Korrocorp</a></b> — games, apps and AI tools.<br>
  <a href="https://korrocorp.com">korrocorp.com</a> · <a href="https://x.com/korrocorp">X @korrocorp</a> · <a href="https://discord.gg/RSBHHjxnYt">Discord</a> · <a href="https://github.com/KorroAi">GitHub</a>
</p>


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh

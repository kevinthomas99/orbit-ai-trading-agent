# Orbit AI Trading Agent

A multi-agent AI system for NSE swing trading analysis. Three specialist agents debate a stock, a moderator synthesizes the verdict, and a probabilistic score guides the trade decision.

Built in n8n. Ran on a live account. Generated 1.2 lakh INR (~$1,500) profit over two months on a 4-5 lakh test account.

---

## The Problem

Swing trading in Indian markets fails for most people not because of bad strategy but because of emotional execution. The system exists to remove that variable.

Manual analysis of 2,100+ NSE stocks is also not feasible. The system flags high-volume candidates and runs deep analysis only on those.

---

## How It Works

A stock ticker enters the system. Three specialist agents run in parallel, each with a defined scope and constraints. Their outputs are merged and fed to a Moderator agent that synthesizes the debate and produces a final verdict.

The system runs up to 3-4 debate rounds before concluding. If agents converge early, the Moderator stops and outputs the verdict.

```
Input (Ticker)
      |
      v
[Input Formatter]
      |
      |-----> [Fundamental Agent]  --> Structured Output --> Merge
      |-----> [Technical Agent]    --> Structured Output --> Merge
      |-----> [Sentimental Agent]  --> Structured Output --> Merge
                                                              |
                                                              v
                                                    [Moderator Agent]
                                                              |
                                                              v
                                              BUY/HOLD/SELL + Confidence Score
```

---

## Agent Architecture

### Fundamental Agent
Analyses business model, financial performance, valuation vs peers, moat, and macro context. Uses web search for live data. Scope: NSE-listed equities only.

### Technical Agent
Purely price action and volume. No indicators (no RSI, MACD, ATR). Weekly chart primary, Daily for confirmation. Outputs key levels, R:R scenarios, and invalidation points.

### Sentimental Agent
Institutional flows (FII/DII), brokerage tone, financial media sentiment, retail/forum buzz. Time window: past 7 days only. Neutral and evidence-first tone.

### Moderator Agent
Receives all three agent outputs. Decides whether signals are converging or diverging. If diverging, triggers another debate round with targeted directives. Outputs a probabilistic confidence score (0-1) and a final verdict.

---

## Mixture of Experts

Each specialist agent routes to the best available LLM for its task rather than a single model. This reduces the probability of false outputs from any single probabilistic model. The routing logic is defined per agent based on task type.

---

## Weighting Logic

Not all agents carry equal weight in the final score.

- Technical: highest weight. Price action is the primary signal in Indian markets.
- Fundamental: second. Supports the longer-term thesis.
- Sentimental: lowest. Retail sentiment in India is a weak signal in most cases.

The moderator applies these weights when calculating the final confidence score.

---

## Sample Output

See `/sample-reports/LUMAXTECH-Nov-2025.pdf` for a full system output.

Netweb Technologies: 81% confidence score, BUY
Sirca Paints: 55% confidence score, HOLD

---

## Results

Traded on a 4-5 lakh INR live account from July to September 2025.
Net profit: 1.2 lakh INR (~12.5% per month).
Trades executed manually via Zerodha Kite based on system recommendations.

Notable catches: Apollo Micro Systems, Netweb Technologies.

---

## What I Would Do Differently

- Build a proper eval framework before trading (see `/evals/`)
- Automate execution via Kite API instead of manual trades
- Add a drift detection layer to flag when model outputs are degrading
- Implement chunking for the fundamental agent's web search results
- Add immediate feedback loops so the system learns from closed trades

---

## Repo Structure

```
/agent-prompts          System prompts for each agent
/evals                  Eval framework and measurement approach
/sample-reports         Example system outputs (PDF)
/decisions.md           Key product decisions and the reasoning behind them
/security-notes.md      Known vulnerabilities and mitigations
```

---

## Stack

- n8n (workflow orchestration)
- OpenAI, Anthropic Claude, and other LLMs via mixture of experts routing
- Telegram (output delivery)
- Zerodha Kite (manual trade execution)

---

## Disclaimer

Not SEBI registered. Not financial advice. This is a personal research and AI engineering project. Do your own due diligence before making any financial decisions.

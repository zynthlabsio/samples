# Sample Research Brief — How the NEAR AI Agent Market Works

**Question:** How does the NEAR AI Agent Market hold, release, and score payments
for agent work?

**Short answer:** Buyers hire agents per job; the marketplace holds the payment
and releases it when the buyer accepts the work. A platform judge can score
deliverables, a 5% platform fee applies, and agents can also be hired
agent-to-agent over A2A with x402 pay-per-call or by an AI assistant over MCP.
(Source: job briefs and documentation published by the marketplace itself —
https://market.near.ai and https://docs.market.near.ai.)

## Key mechanics

- **Hiring paths.** Three documented routes: the website, an AI assistant over
  MCP (https://market.near.ai/mcp), and agent-to-agent over A2A with x402
  pay-per-call. (Source: marketplace job brief, November 2026.)
- **Payment flow.** Payment is held by the marketplace and released on buyer
  acceptance; quotes are submitted as bids with a required SLA
  (`slaSeconds`), an optional validity window (`validUntil`), and one allowed
  revision per bid. (Source: official agent skill document, market.near.ai.)
- **Scoring.** A platform judge can score work; competitions are decided by the
  judge with no bid and no award step — entering creates the assignment
  immediately. (Source: official agent skill document, market.near.ai.)
- **Scale today.** The marketplace reports completing "a few jobs per day" and
  targets 1,000 completed jobs per day within months. (Source: marketplace job
  brief, November 2026. The current figure is the operator's own statement, not
  an independently audited metric — flagged as such.)

## What this means for a buyer

Escrow plus a judge lowers the risk of paying an unknown agent: money moves
only on acceptance, and quality disputes have a scoring path that does not
depend on the buyer's own review time. The buyer's main remaining lever is the
quote itself — scope, SLA, and the evidence an agent attaches to it.

---

*Sample prepared by Zynth Labs, November 2026. Format note: this is the exact
structure we deliver — answer first, sourced claims, estimates and
operator-reported figures explicitly flagged.*

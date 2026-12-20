# Hi, I'm Paulo Faulstich

**Technical product manager and exited founder, building 0→1 products in fintech, payments and AI.**

My roots in software engineering taught me to connect product strategy with the systems that deliver it: payments, ledgers, APIs, loyalty platforms and tokenization, from framing the problem to leading delivery and testing the technical details.

Currently, I lead fintech and Web3 product work across payments, rewards, wallets and partner integrations. Before that, I co-founded a digital product studio of about 70 people and built products for brands such as UnitedHealthcare, Qualcomm, Microsoft, Audi and Red Bull. The studio was later acquired, and so was the civic engagement app we spun off from it.

## Current focus

I'm bringing **applied AI into financial products and operations**: agents that act inside limits a server enforces, a person approving what the agent may not do alone, and evals that measure where the agent fails before anyone relies on it.

I care about whether a system solves a useful problem, how it behaves when things go wrong, and what it costs to operate.

## Product cases

Each case goes from the problem to working code, with PM artifacts (problem frame, PRD, metrics, roadmap), AI evals where there is an agent, and a short walkthrough video in the README. The last card is Fintech Cookbook, an open-source series about product decisions in fintech.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/paulo-faulstich/trilho-pay"><img src="assets/cases/trilho-pay.png" alt="Trilho Pay console: payment volume, approval rate and approvals waiting" width="100%"></a>
<h3><a href="https://github.com/paulo-faulstich/trilho-pay">Trilho Pay</a></h3>
<sub>Payments · API platform · AI agents</sub>
<p>A sandbox payments API with a ledger, webhooks and a console for developers and operations. An AI agent handles routine refunds inside server-enforced limits, and the rest waits for a person.</p>
<a href="https://github.com/paulo-faulstich/trilho-pay"><img src="https://img.shields.io/badge/Case_%26_walkthrough-24292f?style=flat-square" alt="Case & walkthrough"></a>
<a href="https://github.com/paulo-faulstich/trilho-pay/tree/main/docs/product"><img src="https://img.shields.io/badge/PM_artifacts-1F5C63?style=flat-square" alt="PM artifacts"></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/paulo-faulstich/hedera-agent-wallet"><img src="assets/cases/agent-wallet.png" alt="Agent Wallet: a purchase above the mandate limit waiting for the user's signature" width="100%"></a>
<h3><a href="https://github.com/paulo-faulstich/hedera-agent-wallet">Agent Wallet</a></h3>
<sub>Agentic commerce · Tokenization · Digital assets</sub>
<p>A wallet on Hedera where the user signs a spending mandate for a shopping agent. The network holds the budget and refuses unknown payees, anything above a limit waits for the user's signature, and every action lands on an audit log the agent cannot write.</p>
<a href="https://github.com/paulo-faulstich/hedera-agent-wallet"><img src="https://img.shields.io/badge/Case_%26_walkthrough-24292f?style=flat-square" alt="Case & walkthrough"></a>
<a href="https://github.com/paulo-faulstich/hedera-agent-wallet/tree/main/pm-operating-model"><img src="https://img.shields.io/badge/PM_artifacts-1F5C63?style=flat-square" alt="PM artifacts"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/paulo-faulstich/ev-charging-billing"><img src="assets/cases/ev-chargeops.png" alt="EV ChargeOps closing: the agent's proposed fixes, each approved by the manager" width="100%"></a>
<h3><a href="https://github.com/paulo-faulstich/ev-charging-billing">EV ChargeOps</a></h3>
<sub>Billing · Reconciliation · AI evals</sub>
<p>Billing for shared EV chargers, with a monthly closing residents can audit. When a month is blocked, an AI agent investigates and proposes the fixes, and the manager approves each one.</p>
<a href="https://github.com/paulo-faulstich/ev-charging-billing"><img src="https://img.shields.io/badge/Case_%26_walkthrough-24292f?style=flat-square" alt="Case & walkthrough"></a>
<a href="https://github.com/paulo-faulstich/ev-charging-billing/tree/main/docs/product"><img src="https://img.shields.io/badge/PM_artifacts-1F5C63?style=flat-square" alt="PM artifacts"></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/paulo-faulstich/citizen-assist-ai"><img src="assets/cases/citizen-assist-ai.png" alt="Citizen Assist AI home with GOV.BR service topics" width="100%"></a>
<h3><a href="https://github.com/paulo-faulstich/citizen-assist-ai">Citizen Assist AI</a></h3>
<sub>GovTech · Human-in-the-loop · AI agents</sub>
<p>A guide to 15 verified GOV.BR services with deterministic answers, each with its source and the date it was checked. An AI agent rereads the official pages and proposes cited fixes a person approves.</p>
<a href="https://github.com/paulo-faulstich/citizen-assist-ai"><img src="https://img.shields.io/badge/Case_%26_walkthrough-24292f?style=flat-square" alt="Case & walkthrough"></a>
<a href="https://github.com/paulo-faulstich/citizen-assist-ai/blob/main/docs/maintenance-agent-evals.md"><img src="https://img.shields.io/badge/Agent_evals-1F5C63?style=flat-square" alt="Agent evals"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/paulo-faulstich/rpc-reliability-monitor"><img src="assets/cases/rpc-monitor.png" alt="RPC Monitor dashboard comparing three providers on the same feed" width="100%"></a>
<h3><a href="https://github.com/paulo-faulstich/rpc-reliability-monitor">RPC Reliability Monitor</a></h3>
<sub>Web3 infrastructure · Observability · Reliability</sub>
<p>A health check for a Web3 product's RPC layer: it compares providers on the same data feed and recommends which one to trust.</p>
<a href="https://github.com/paulo-faulstich/rpc-reliability-monitor"><img src="https://img.shields.io/badge/Case_%26_walkthrough-24292f?style=flat-square" alt="Case & walkthrough"></a>
<a href="https://github.com/paulo-faulstich/rpc-reliability-monitor/tree/main/pm-operating-model"><img src="https://img.shields.io/badge/PM_artifacts-1F5C63?style=flat-square" alt="PM artifacts"></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/paulo-faulstich/fintech-cookbook"><img src="assets/cases/fintech-cookbook.png" alt="Fintech Cookbook — One fintech product decision. One experiment you can run. Every two weeks." width="100%"></a>
<h3><a href="https://github.com/paulo-faulstich/fintech-cookbook">Fintech Cookbook</a></h3>
<sub>Compliance · Payments · Open source</sub>
<p>Each recipe explores a real-world fintech problem, the product decision behind it, and how to measure success. You can run every experiment yourself using simulated data or a sandbox.</p>
<a href="https://github.com/paulo-faulstich/fintech-cookbook"><img src="https://img.shields.io/badge/Recipes-24292f?style=flat-square" alt="Recipes"></a>
<a href="https://paulofaulstich.com/fintech-cookbook/"><img src="https://img.shields.io/badge/Newsletter-1F5C63?style=flat-square" alt="Newsletter"></a>
</td>
</tr>
</table>

## How I work

Start with the user's problem. Build a small version to test the assumptions. Examine the evidence, explain the trade-offs, and use what changed to inform the next product decision.

[paulofaulstich.com](https://paulofaulstich.com) · [LinkedIn](https://www.linkedin.com/in/paulofaulstich/)

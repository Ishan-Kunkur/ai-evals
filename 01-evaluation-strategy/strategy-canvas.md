# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For top 50 enterprise accounts, Ascend IQ promises to deliver reliable market intelligence so that they can develop actionable roadmaps 

**Top 3 trust metrics:**
- **Latency**, Response speed (P95 / P99). Slow kills engagement.
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **Robustness**, Coherence on messy, adversarial, out-of-scope inputs.

**Why these three:** Latency - Response time should be fast. VP level customers do not have the time or patience to wait for a long time to get data
Hallucination Rate - Should be low. Especially given financial and market data points 
Robustness - Since the customers will be using natural language inputs, chances of high error rates on inputs can be high. Need more assurance.

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ Latency
Prioritize hallucination rate over latency because fast incorrect answers will erode trust immediately

### Trade-off 2 · Latency ↔ Robustness
Prioritize Latency over Robustness. Incorrect inputs can lead to incorrect responses. Can attribute it to User education and develop training on how to use the product so that we can get better responses.

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
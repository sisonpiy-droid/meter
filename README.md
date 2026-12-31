# Meter

An open audit of what an inference bill actually costs. Paste a usage log; Meter computes the effective price you paid per
million output tokens against the price list you were quoted, and shows where the difference comes from: retries, failures,
prompt overhead, and which endpoint you sent the work to.

Built for India AI Fest 2027, idea submission round.

Live: https://sisonpiy-droid.github.io/meter/

## What it does

- Parses a CSV log: `time,provider,model,prompt_tokens,completion_tokens,latency_ms,status`.
- Prices every row against an editable price list (input and output price per million tokens, per provider).
- Reports the effective price per million output tokens, and the uplift caused by calls that were billed but produced little
  or no output.
- Breaks spend down by endpoint, and prices the same token volume at the cheapest endpoint in the log, which is the number a
  buyer can act on today.
- Runs entirely in the browser. The log never leaves the page.

## Sample result

On the synthetic log the page generates (240 calls, three endpoints, 10% of calls retried or failed):

- Effective price: $1.44 per million output tokens, against $1.35 if every call had succeeded first time (1.07x).
- Per-endpoint spread: $0.99 to $1.99 per million output tokens for the same token mix, a 2x difference.
- Input spend is 54.2% of the total bill, which is where the leverage is.
- The same tokens at the cheapest endpoint in the log: $0.079 instead of $0.116, 32% less.

## Why cost is not the whole story

A price list tells you what a token costs. It does not tell you what model you are paying for. Providers may quantize,
watermark or fine-tune the model behind an API, which changes its output distribution, and the paper below found that in
practice some endpoints did exactly that without saying so.

Model Equality Testing: Which Model Is This API Serving? - Irena Gao, Percy Liang, Carlos Guestrin. ICLR 2025.
arXiv:2410.20247. An MMD-based two-sample test, median 77.4% power against a range of distortions at about 10 samples per
prompt. Applied to commercial Llama endpoints in summer 2024, 11 of 31 served a different output distribution than Meta's
reference weights.

## What is not built

- No live probing of any provider. Meter audits logs you already have; it does not call APIs and it does not verify a model's
  identity itself.
- The price list is editable and starts with example numbers, not a scraped or current price feed.
- The counterfactual assumes the same tokens could be sent to a different endpoint. That is false when models differ in
  capability, so the saving is an upper bound, not a plan.
- Token counts come from your log. If the provider counts tokens differently from your client, this audit inherits that error.

Built with AI coding assistance.

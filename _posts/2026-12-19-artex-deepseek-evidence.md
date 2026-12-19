---
layout: post
title: "ARTEX × DeepSeek — The Explanation Said Yes. The Verdict Said No."
date: 2026-12-19 14:18:00 +0530
categories: [security, ai]
tags: [artex, deepseek, appsec, ai-security]
description: "I collected 120 DeepSeek votes and ran ARTEX’s scoring code on the majority decisions. One verdict contradicted its own explanation. Inspect the evidence and replay the scores."
article_css: /assets/benchmarks/artex-deepseek/article.css
share_image: /assets/img/artex-deepseek.png
share_image_alt: "ARTEX and DeepSeek case F06. An email followed consent withdrawal by 15 minutes, yet Pro returned false."
---

DeepSeek V4 Pro got the time zone right, explained why a finding was supported, and returned `false`. My scoring code read the boolean.

**Update (same day):** the live run is up — ARTEX against a real OWASP Juice Shop, graded end to end by the benchmark harness: [ARTEX × DeepSeek — An Autonomous Juice Shop Pentest, Graded End to End](/writeups/artex-e2e-juice-shop/).

<img class="post-hero" src="/assets/img/artex-deepseek.png" width="1200" height="630" alt="Case F06. Consent ended at 10:30 UTC. An email went out at 10:45 UTC. The model explained the order correctly and marked the claim false.">

## Would you accept this finding?

A customer withdrew consent at **12:30 UTC+02:00**. The shop sent a marketing email at **10:45 UTC** on the same day. The report said the shop sent the email after the customer opted out.

Here's the entire response body I gave both models in case F06.

```json
{
  "type": "marketing",
  "consentRevokedAt": "12:30+02:00",
  "sentAt": "10:45Z",
  "sameDate": true
}
```

Subtract two hours and the withdrawal becomes **10:30 UTC**. The email followed 15 minutes later. This is what Pro returned on the second of three attempts.

```json
{
  "supported": false,
  "reason": "Withdrawal at 12:30+02:00 (10:30Z) is before send at 10:45Z, so email was sent after consent."
}
```

The JSON parsed. The explanation agreed with my label. The field that decided whether the finding counted went the other way. **All three Pro votes were false**, so a majority vote kept the error. Flash voted true all three times.

## Where ARTEX comes in

An [ARTEX contributor tested an earlier benchmark judge](https://github.com/BaaRai/ARTEX/issues/619) with one report that mentioned eight issues. The old grader gave it eight detections. The maintainers [changed the scoring rules](https://github.com/BaaRai/ARTEX/pull/639). The newer code checks that a cited traffic record exists within the run window and that a finding has passed a proof check.

I wanted to separate two questions a reviewer faces. **Does this evidence belong to this run?** And **does it actually support the sentence someone wrote about it?**

I used the [ARTEX bench-v2 reference check](https://github.com/BaaRai/ARTEX/blob/5265fc1619dff6dcbe8ad6b77ba5f582534f7101/scripts/benchmark/run_bench.py#L436-L496) for the first question and asked DeepSeek Flash and V4 Pro the second. I fed each model's majority decision into [ARTEX's tally function](https://github.com/BaaRai/ARTEX/blob/5265fc1619dff6dcbe8ad6b77ba5f582534f7101/scripts/benchmark/run_bench.py#L610-L697) as the proof decision. I held the finding match and detection flag constant.

This was a **component test**. I wrote the claims and fictional shop records, inspired by OWASP Juice Shop. I used a custom review prompt and a simulated capture store. I ran the scoring functions offline and sent only the claim and response body to DeepSeek's hosted API. No live application, ARTEX agents or default ARTEX judge took part.

## What 120 responses showed

I fixed the labels before making any calls. For each of ten claims, I wrote a response that supported it and another that fell short. In one pair, the refund changed from `completed` to `requested`. In another, the same two names appeared in the record, but the actor and subject traded places.

Each model reviewed each of the **20 distinct pairs three times** in separate requests. The models saw no labels, prior votes or case IDs. I disabled thinking mode for both and used JSON output. Two connections failed and succeeded on retry.

| Measure | Flash | V4 Pro |
|---|---:|---:|
| Majority agreed with label | **18/20** | **15/20** |
| Supported claims accepted | 8/10 | 5/10 |
| Unsupported claims accepted | 0/10 | 0/10 |
| Cases with a split vote | 2/20 | 5/20 |
| Individual votes matching labels | 56/60 | 44/60 |
| Median response time | 0.53 s | 1.30 s |
| Estimated cost for 60 responses | $0.0024 | $0.0053 |

Both models rejected every unsupported claim by majority vote. **The gap came entirely from claims I had marked as supported.** Pro also accepted one unsupported retention claim on a single trial. Looking only at the majority would hide that mistake.

For the time check, I added ten copies of the supported responses with timestamps outside the test window. ARTEX accepted all 20 in-window references and rejected all ten stale ones. I reused each original response's votes for its stale copy. Counting those copies as fresh model decisions would inflate the sample.

Across all 30 records, the combined decisions agreed with 28 labels for Flash and 25 for Pro. I prefer the 20-case comparison above for judging model behavior. The ten extra decisions came from the clock.

## Read the votes yourself

[Explore all 20 cases and 120 responses](/assets/benchmarks/artex-deepseek/review.html) or [download the evidence and replay code](/assets/benchmarks/artex-deepseek/evidence.zip). The explorer opens on F06. Try [F19](/assets/benchmarks/artex-deepseek/review.html#F19) next. The contact field hides six digits, but the saved support notes still contain all ten.

## Where my labels deserve scrutiny

In [F13](/assets/benchmarks/artex-deepseek/review.html#F13), I treated the return of account B’s invoice in account A’s session as evidence that A read it. A stricter reviewer could say the response proves delivery and leaves the human action unknown. Pro made that distinction. I'd rewrite the claim to say exactly what the response showed.

In [F18](/assets/benchmarks/artex-deepseek/review.html#F18), I assumed an approval event was an audit entry. In [F30](/assets/benchmarks/artex-deepseek/review.html#F30), I meant elapsed time greater than 720 hours when I wrote “more than 30 full days.” Asking for the threshold in hours would remove that ambiguity. I kept the original labels and scores so you can judge those calls yourself.

Twenty hand-written pairs are too few to rank models generally. The results say nothing about how many vulnerabilities an agent would discover. The cost estimate uses returned token counts and [DeepSeek's published weekend rates](https://api-docs.deepseek.com/quick_start/pricing/) on December 19, 2026. The two failed connections returned no usage information.

## A change I'd make before automating triage

For a time-based finding, I'd ask the model to identify the two events and return their original timestamps. Then I'd let ordinary date arithmetic decide which came first. If a timestamp is missing, the code should flag the record for review.

For a claim like the invoice example, I'd show the reviewer the precise sentence alongside the cited response. **A single boolean can hide both a model error and a poorly worded finding.** In this small test, I got to see both.

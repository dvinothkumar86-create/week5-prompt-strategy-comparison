## 1. Which strategy won, and on what dimension?

Structured prompting had the best exact-match accuracy, averaging 2.9 out of 3 fields, and all four strategies had a 100% parse rate. CoT had the highest average judge score (3.7 out of 4) and the lowest total extraction cost ($0.000344). Few-shot had the shortest median latency at 1.343 seconds, but it also had the highest total extraction cost ($0.000470). So, there wasn’t one clear winner across every measure.

These cost totals cover extraction calls only, not the separate judge calls.

## 2. What surprised me?

I was surprised that the small punctuation differences in company names lowered exact-match accuracy. For j08, every strategy added a period to the company name, so each scored 2 out of 3 even though the other two fields were correct. I also found an interesting mismatch in the judging: CoT received a judge score of 4 for j08 despite its exact-match score being 2 out of 3. Zero-shot also returned “Northwind Ltd.” for j02, while the gold answer was “Northwind Ltd,” lowering that result to 2 out of 3. For j05, the posting said no prior experience was required; structured prompting returned `0`, while the other strategies returned `null`. This showed me that prompts need to make the difference between “zero years required” and “no requirement stated” clear. For j10, every strategy correctly returned null because no specific experience requirement was stated; this was a useful check that null is different from zero years required.

## 3. For my capstone domain, which strategy would I reach for first?

For my Agentic and RAG capstone, I would start with structured prompting. Its defined output format should make extracted information easier to validate and pass between steps, and it had the highest average accuracy in this comparison. I would still check the results against examples from my own domain before relying on it.

## 4. If I had another day, what would I try next?

I would add more job postings, especially examples involving missing requirements, zero years of experience, and punctuation in company names. I would refine the prompts to handle those cases consistently, then compare the strategies again. I would also review judge scores alongside exact-match accuracy because the two measures did not always agree.
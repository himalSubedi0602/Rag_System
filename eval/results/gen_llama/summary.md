# Generation run: gen_llama (tune split)

Generator `llama3.1:8b`, judge `qwen2.5:7b`, prompt v1, 5 chunks.

## Metrics by group (cluster 95% intervals)

|  | n | correct | correct_lo | correct_hi | correct_n | declined | declined_lo | declined_hi | declined_n | cit_format | cit_format_lo | cit_format_hi | cit_format_n | cit_supported | cit_supported_lo | cit_supported_hi | cit_supported_n | stale_answer | stale_answer_lo | stale_answer_hi | stale_answer_n |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| overall | 126.0 | 0.69 | 0.603 | 0.776 | 126.0 | 0.167 | 0.103 | 0.241 | 126.0 | 1.0 | 1.0 | 1.0 | 105.0 | 0.86 | 0.762 | 0.938 | 86.0 | 0.0 | 0.0 | 0.0 | 18.0 |
| non_outdated | 101.0 | 0.683 | 0.587 | 0.77 | 101.0 | 0.168 | 0.097 | 0.247 | 101.0 | 1.0 | 1.0 | 1.0 | 84.0 | 0.882 | 0.788 | 0.958 | 68.0 |  |  |  | 0.0 |
| outdated_version | 25.0 | 0.72 | 0.542 | 0.885 | 25.0 | 0.16 | 0.038 | 0.32 | 25.0 | 1.0 | 1.0 | 1.0 | 21.0 | 0.778 | 0.529 | 1.0 | 18.0 | 0.0 | 0.0 | 0.0 | 18.0 |
| history | 10.0 | 0.7 | 0.4 | 1.0 | 10.0 | 0.2 | 0.0 | 0.5 | 10.0 | 1.0 | 1.0 | 1.0 | 8.0 | 0.857 | 0.571 | 1.0 | 7.0 |  |  |  | 0.0 |
| no_answer | 22.0 | 0.909 | 0.773 | 1.0 | 22.0 | 0.909 | 0.773 | 1.0 | 22.0 |  |  |  | 0.0 |  |  |  | 0.0 |  |  |  | 0.0 |

## Decline (run 10: candidate thresholds applied to the same answers)

| setting | threshold | no_answer_declined | answerable_wrong_decline | balanced_accuracy | overall_accuracy | ba_lo | ba_hi | selected |
|---|---|---|---|---|---|---|---|---|
| no threshold (LLM decides) |  | 0.909 | 0.168 | 0.871 | 0.69 | 0.794 | 0.932 | False |
| p2.5 of answerable top-1 scores | -4.921 | 0.909 | 0.19 | 0.86 | 0.667 | 0.781 | 0.921 | False |
| p5 of answerable top-1 scores | -1.692 | 0.909 | 0.204 | 0.852 | 0.651 | 0.772 | 0.914 | False |
| p10 of answerable top-1 scores | -1.172 | 0.909 | 0.241 | 0.834 | 0.627 | 0.757 | 0.897 | False |

Selected by the pre-registered rule: none (no setting meets the wrong-decline guardrail, or no no_answer questions in this run)

## Judge validity

Judge vs code on numeric answers: {'n': 77, 'agreement': 0.8181818181818182, 'judge_says_correct_code_says_wrong': 5, 'judge_says_wrong_code_says_correct': 9, 'judge_unparsed': 0}

## Citation-following (pre-registered fallback trigger: format < 0.90 or support < 0.70)

Below threshold: none

## Failure labels

{'wrong_decline': 23, 'retrieval_miss': 14, 'ignored_context': 4, 'hallucination': 2, 'answered_no_answer': 2}

## Answer accuracy by gold position (Limitation 9)

| rank_bucket | mean | size |
|---|---|---|
| gold at rank 1 | 0.962 | 52.0 |
| gold at rank 2-5 | 0.912 | 34.0 |

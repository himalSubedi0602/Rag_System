# Generation run: gen_final (test split)

Generator `llama3.1:8b`, judge `qwen2.5:7b`, prompt v1, 5 chunks.

## Metrics by group (cluster 95% intervals)

|  | n | correct | correct_lo | correct_hi | correct_n | declined | declined_lo | declined_hi | declined_n | cit_format | cit_format_lo | cit_format_hi | cit_format_n | cit_supported | cit_supported_lo | cit_supported_hi | cit_supported_n | stale_answer | stale_answer_lo | stale_answer_hi | stale_answer_n |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| overall | 33.0 | 0.667 | 0.5 | 0.815 | 33.0 | 0.152 | 0.032 | 0.275 | 33.0 | 1.0 | 1.0 | 1.0 | 28.0 | 0.864 | 0.727 | 1.0 | 22.0 | 0.0 | 0.0 | 0.0 | 7.0 |
| non_outdated | 19.0 | 0.579 | 0.381 | 0.778 | 19.0 | 0.158 | 0.0 | 0.35 | 19.0 | 1.0 | 1.0 | 1.0 | 16.0 | 0.818 | 0.583 | 1.0 | 11.0 |  |  |  | 0.0 |
| outdated_version | 14.0 | 0.786 | 0.533 | 1.0 | 14.0 | 0.143 | 0.0 | 0.278 | 14.0 | 1.0 | 1.0 | 1.0 | 12.0 | 0.909 | 0.75 | 1.0 | 11.0 | 0.0 | 0.0 | 0.0 | 7.0 |
| history | 2.0 | 0.5 | 0.0 | 1.0 | 2.0 | 0.5 | 0.0 | 1.0 | 2.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |  |  |  | 0.0 |
| no_answer | 3.0 | 1.0 | 1.0 | 1.0 | 3.0 | 1.0 | 1.0 | 1.0 | 3.0 |  |  |  | 0.0 |  |  |  | 0.0 |  |  |  | 0.0 |

## Decline (run 10: candidate thresholds applied to the same answers)

| setting | threshold | no_answer_declined | answerable_wrong_decline | balanced_accuracy | overall_accuracy | ba_lo | ba_hi | selected |
|---|---|---|---|---|---|---|---|---|
| no threshold (LLM decides) |  | 1.0 | 0.167 | 0.917 | 0.667 | 0.855 | 0.974 | False |
| p2.5 of answerable top-1 scores | -2.241 | 1.0 | 0.194 | 0.903 | 0.636 | 0.825 | 0.974 | False |
| p5 of answerable top-1 scores | -1.47 | 1.0 | 0.194 | 0.903 | 0.636 | 0.825 | 0.974 | False |
| p10 of answerable top-1 scores | -0.504 | 1.0 | 0.25 | 0.875 | 0.576 | 0.799 | 0.955 | False |

Selected by the pre-registered rule: none (no setting meets the wrong-decline guardrail, or no no_answer questions in this run)

## Judge validity

Judge vs code on numeric answers: {'n': 20, 'agreement': 0.85, 'judge_says_correct_code_says_wrong': 3, 'judge_says_wrong_code_says_correct': 0, 'judge_unparsed': 0}

## Citation-following (pre-registered fallback trigger: format < 0.90 or support < 0.70)

Below threshold: none

## Failure labels

{'wrong_decline': 6, 'retrieval_miss': 5, 'ignored_context': 2}

## Answer accuracy by gold position (Limitation 9)

| rank_bucket | mean | size |
|---|---|---|
| gold at rank 1 | 0.917 | 12.0 |
| gold at rank 2-5 | 1.0 | 10.0 |

# Phase 8 report: gen_final (test split)

Generator `llama3.1:8b`, judge `qwen2.5:7b`, prompt v1, 5 chunks. Decline setting: none (no decline setting was selected (none meets the wrong-decline guardrail)).

## Chosen system: metrics by group (cluster 95% intervals)

| group | n | answer accuracy | declined | citation format | citation support | stale answer |
|---|---|---|---|---|---|---|
| overall | 33 | 0.667 [0.50, 0.81] | 0.152 [0.03, 0.28] | 1.000 [1.00, 1.00] | 0.864 [0.73, 1.00] | 0.000 [0.00, 0.00] |
| non_outdated | 19 | 0.579 [0.38, 0.78] | 0.158 [0.00, 0.35] | 1.000 [1.00, 1.00] | 0.818 [0.58, 1.00] |  |
| outdated_version | 14 | 0.786 [0.53, 1.00] | 0.143 [0.00, 0.28] | 1.000 [1.00, 1.00] | 0.909 [0.75, 1.00] | 0.000 [0.00, 0.00] |
| history | 2 | 0.500 [0.00, 1.00] | 0.500 [0.00, 1.00] | 1.000 [1.00, 1.00] | 1.000 [1.00, 1.00] |  |
| no_answer | 3 | 1.000 [1.00, 1.00] | 1.000 [1.00, 1.00] |  |  |  |

Answer accuracy on `overall`: chosen system **0.667**, LLM deciding alone 0.667.

## Decline (chosen system)

no_answer declined: 1.000 (n = 3) | answerable wrongly declined: 0.167 (n = 36) | balanced accuracy: 0.917

## Judge validity

Judge vs code on 20 numeric answers: agreement **0.850**; judge says correct where code says wrong: 3; judge says wrong where code says correct: 0; judge replies not parsed: 0.

## Hand audit (judge_audit.md)

30 audit rows, not marked yet (fill the last column with agree / disagree).

## Failure report (chosen system; one label per wrong answer)

13 wrong answers of 39 questions.

| label | meaning | count | share of wrong |
|---|---|---|---|
| answered_no_answer | answered a no_answer question instead of declining | 0 | 0.00 |
| wrong_decline | declined an answerable question | 6 | 0.46 |
| retrieval_miss | no gold chunk in the top 5 | 5 | 0.38 |
| stale_fact | stated the old value | 0 | 0.00 |
| hallucination | no usable citation, or cites no chunk with the gold quote | 0 | 0.00 |
| ignored_context | gold chunk in the top 5, cited, but the answer is wrong | 2 | 0.15 |

**wrong_decline** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| hi-01 | What was GitLab's nightly hotel limit in its 2023 travel and expense policy? | $250 USD per night. | I couldn't find this in the documents. |  |
| lk-08 | How long does GitLab retain its annual risk assessment report? | 2 years. | I couldn't find this in the documents. |  |

**retrieval_miss** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| ex-01 | What is PhishArm used for at GitLab? | It is the preferred way (Option 1) to report phishing emails. | According to excerpt [1], PhishArm is used to submit emails to GitLab's Security Team for further investigation. To submit an email via PhishArm, you can selec… |  |
| lk-24 | Under North Lanarkshire Council's IT acceptable use policy, is personal use of council IT monitored? | Yes, all personal use is subject to the same monitoring as business use. | According to the policy, users are instructed to follow the acceptable use principles, which include "Do not... use IT assets for personal use without prior ap… |  |

**ignored_context** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| md-07 | Which third parties deliver GitLab's annual security awareness training and its phishing simulations? | Right Hand Cybersecurity delivers the annual security awareness training; ProofPoint runs the phish… | According to the excerpts, the third parties that deliver GitLab's annual security awareness training and its phishing simulations are: * For security awarenes… | 1 |
| rp-02 | Under the University of Cambridge's Hybrid Working Policy, where must the remote working environment be? | Within the UK (the 2023 policy states the remote working environment will be based within the UK; t… | The remote working environment must be based within the UK. [1]1.1, [4]2.3, [5]2.3 | 4 |

## Limitation 9: accuracy by gold-chunk rank (LLM answers, not declined, `overall`)

| gold chunk at | n | answer accuracy [95% CI] |
|---|---|---|
| rank 1 | 12 | 0.917 [0.77, 1.00] |
| rank 2 | 5 | 1.000 [1.00, 1.00] |
| rank 3-5 | 5 | 1.000 [1.00, 1.00] |

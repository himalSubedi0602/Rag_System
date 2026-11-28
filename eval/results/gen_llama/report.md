# Phase 8 report: gen_llama (tune split)

Generator `llama3.1:8b`, judge `qwen2.5:7b`, prompt v1, 5 chunks. Decline setting: none (no decline setting was selected (none meets the wrong-decline guardrail)).

## Chosen system: metrics by group (cluster 95% intervals)

| group | n | answer accuracy | declined | citation format | citation support | stale answer |
|---|---|---|---|---|---|---|
| overall | 126 | 0.690 [0.60, 0.78] | 0.167 [0.10, 0.24] | 1.000 [1.00, 1.00] | 0.860 [0.76, 0.94] | 0.000 [0.00, 0.00] |
| non_outdated | 101 | 0.683 [0.59, 0.77] | 0.168 [0.10, 0.25] | 1.000 [1.00, 1.00] | 0.882 [0.79, 0.96] |  |
| outdated_version | 25 | 0.720 [0.54, 0.88] | 0.160 [0.04, 0.32] | 1.000 [1.00, 1.00] | 0.778 [0.53, 1.00] | 0.000 [0.00, 0.00] |
| history | 10 | 0.700 [0.40, 1.00] | 0.200 [0.00, 0.50] | 1.000 [1.00, 1.00] | 0.857 [0.57, 1.00] |  |
| no_answer | 22 | 0.909 [0.77, 1.00] | 0.909 [0.77, 1.00] |  |  |  |

Answer accuracy on `overall`: chosen system **0.690**, LLM deciding alone 0.690.

## Decline (chosen system)

no_answer declined: 0.909 (n = 22) | answerable wrongly declined: 0.168 (n = 137) | balanced accuracy: 0.871

## Judge validity

Judge vs code on 77 numeric answers: agreement **0.818**; judge says correct where code says wrong: 5; judge says wrong where code says correct: 9; judge replies not parsed: 0.

## Hand audit (judge_audit.md)

30 audit rows: agree 27, disagree 3 (10% of marked), unmarked 0, unclear 0.
Disagreements: ov-38 (judge said CORRECT), pp-05 (judge said INCORRECT), ex-08 (judge said INCORRECT).

## Failure report (chosen system; one label per wrong answer)

45 wrong answers of 159 questions.

| label | meaning | count | share of wrong |
|---|---|---|---|
| answered_no_answer | answered a no_answer question instead of declining | 2 | 0.04 |
| wrong_decline | declined an answerable question | 23 | 0.51 |
| retrieval_miss | no gold chunk in the top 5 | 14 | 0.31 |
| stale_fact | stated the old value | 0 | 0.00 |
| hallucination | no usable citation, or cites no chunk with the gold quote | 2 | 0.04 |
| ignored_context | gold chunk in the top 5, cited, but the answer is wrong | 4 | 0.09 |

**answered_no_answer** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| na-12 | How many days of bereavement leave does the University of Waikato give for the death of a grandparent? | I couldn't find this in the documents. | According to the University of Waikato's Annual Leave Management Policy [1], annual leave means a holiday, other than a public holiday, to which staff members … |  |
| na-23 | How many paid days off does St Mary's University give staff for moving house? | I couldn't find this in the documents. | According to [2], St Mary's University allows staff to take an additional 1 day's leave, over and above their existing annual leave entitlement, to move house,… |  |

**wrong_decline** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| hi-04 | How long was US parental leave at GitLab under the 2022 leave policy? | 12 weeks. | I couldn't find this in the documents. |  |
| hi-12 | Under GitLab's 2023 expense policy, could room service be expensed as a meal? | No, room service was not reimbursable as a meal. | I couldn't find this in the documents. |  |

**retrieval_miss** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| ex-08 | What is LevelUp at GitLab? | GitLab's internal learning platform, where training such as Data Classification Training is availab… | Based on the provided excerpts, I can answer your question as follows: LevelUp is a learning management software at GitLab that facilitates and centralizes the… |  |
| hi-10 | In GitLab's 2023 Support on-call guide, how long could a new alert go unacknowledged before the Support Manager on-call was alerted? | 15 minutes. | According to the 2023 Support on-call guide [3], a new alert could go unacknowledged for 10 minutes before the Support Manager on-call was alerted. |  |

**hallucination** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| ov-13 | How long do I have to exercise vested GitLab stock options after leaving the company? | 90 days after termination. | If you leave GitLab, you will generally be able to exercise your options that are vested (as of the last day of service). You have a three month window to exer… | 5 |
| ov-26 | How long can a business trip last and still be covered by GitLab's travel insurance? | Less than 180 days. | According to [1] General & Entity Specific Benefits & Information > Company Wide Benefits - Available to All Team Members > Travel, Community & Support > Busin… | 2 |

**ignored_context** examples:

| id | question | expected | answer | gold rank |
|---|---|---|---|---|
| md-03 | Compare Brunel University London's deadline for staff expense claims with GitLab's deadline for vendors to submit invoices. | Brunel: within 3 months from the end of the month the expense was incurred. GitLab vendors: no late… | According to Brunel University London's policy [1], staff expense claims should be submitted within 3 months from the end of the month in which the expense is … | 1 |
| md-10 | What is RED data at GitLab, and how often must access to Red Data systems be reviewed? | RED is GitLab's most sensitive restricted data with explicitly approved, privileged access; access … | According to excerpt [1], RED data at GitLab is the most sensitive data and includes Customer's Data, which is defined as electronic data uploaded/created/gene… | 2 |

## Limitation 9: accuracy by gold-chunk rank (LLM answers, not declined, `overall`)

| gold chunk at | n | answer accuracy [95% CI] |
|---|---|---|
| rank 1 | 52 | 0.962 [0.90, 1.00] |
| rank 2 | 20 | 0.900 [0.76, 1.00] |
| rank 3-5 | 14 | 0.929 [0.77, 1.00] |

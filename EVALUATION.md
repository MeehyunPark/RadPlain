# Chest X-ray code recommendation evaluation

RadPlain 1.1 · December 13, 2026 · [Overview](README.md) · [한국어](EVALUATION.ko.md)

## Suggestions and holds

Of 58 synthetic reports, RadPlain **suggested a number for 25 and held 33 for review**. Of those 33 holds, the test cases called for review in 20 and a numbered suggestion in 13.

| Expected behavior | Expected number suggested | Unexpected number suggested | Held for review | Total |
| --- | ---: | ---: | ---: | ---: |
| Suggest a number | 25 | 0 | 13 | 38 |
| Hold for review | N/A | 0 | 20 | 20 |
| Total | 25 | 0 | 33 | 58 |

The output matched the expected number or hold in **45 of 58 cases**. All 25 suggestions matched the preassigned numbers in this set. The system missed 13 of the 38 cases where a suggestion was expected.

## Where suggestions were missed

| Expected category | Held instead of suggested |
| --- | ---: |
| 8 · Non-tuberculous disease | 4 |
| 9 · Circulatory system disease | 3 |
| 2 · Poor image quality | 2 |
| 1 · Normal | 2 |
| 7 · Suspected pulmonary tuberculosis | 1 |
| 13 · Inactive pulmonary tuberculosis | 1 |

The next review will focus on alternative wording for the same finding and descriptions of image quality. Each change will also be checked for unexpected suggestions in cases that need human review.

## Method and limitations

- We fixed the classification rules before the first evaluation of 60 AI-generated English and Korean examples. Two overlapped with previous material after normalizing case, whitespace and punctuation. We excluded them.
- Expected outputs were assigned when the test cases were written. The comparison used no patient records or independent screening center assessments.
- These results cannot establish clinical accuracy, time savings or performance across all categories. Staff should check each suggestion against the source text.

[Try the chest X-ray demo](https://radplain.pages.dev/) · [36-second walkthrough](radplain-demo.mp4)

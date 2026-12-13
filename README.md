# RadPlain

**From an English radiology report to a Korean screening code.**

RadPlain 1.1 helps screening center staff match an English chest X-ray report to a numbered category on Korea’s general health screening form. The suggested number, Korean label and supporting phrase appear next to the original report.

[**Try the chest X-ray demo**](https://radplain.pages.dev/) · [36-second walkthrough](radplain-demo.mp4) · [Focus mode](https://radplain.pages.dev/#focus) · [한국어](README.ko.md)

## Check the source before copying a code

Open the [web demo](https://radplain.pages.dev/) and paste this synthetic report. No registration or access code is required.

```text
Mild cardiomegaly.
No pleural effusion.
```

For this example, RadPlain suggests **9 · 순환기계 질환** (circulatory system disease). The result highlights `Mild cardiomegaly` as the evidence. After reviewing the source, select **번호 복사** to copy just the number `9`.

![RadPlain shows the original English report beside category 9, its Korean label and the supporting phrase.](radplain-compare.png)

### When the report needs a second look

Try `No interval change.` on its own. The sentence does not say which finding is unchanged. RadPlain flags the sentence for review, withholds the suggestion and disables copying.

![RadPlain flags an incomplete comparison and disables the copy button.](radplain-review.png)

## Processing on the hospital PC

RadPlain’s built-in classification rules run in the browser on the computer in use. RadPlain does not send report text or suggestions to an external server or share them with third parties. There are no external AI API fees.

The input and result clear ten minutes after the last edit or when you select **초기화**. The trial and inquiry forms do not automatically attach report text.

## Hospital trials and customization

The standard edition currently supports **chest X-ray reports only**. We offer custom development for CT and ultrasound reports using each hospital’s Korean code list, standard phrases, abbreviations and data entry rules.

Healthcare institutions can request a free three-month trial for up to three PCs per institution, starting on the first activation date.

[**Request a three-month hospital trial**](https://radplain.pages.dev/#trial) · [**Discuss CT and ultrasound customization**](https://radplain.pages.dev/#contact)

> The examples and screenshots use synthetic reports. Do not enter patient information. RadPlain works with written reports and does not interpret medical images. Suggestions require staff review and are unsuitable for billing or electronic submission.

---

[Chest X-ray evaluation · RadPlain 1.1](EVALUATION.md) documents suggestions and holds for 58 synthetic reports, along with the limits of this test.

Radiologist **Meehyun Park, MD** reviewed examples during the early development of RadPlain.

This repository contains product documentation, demonstrations and evaluation summaries. The classification engine, phrase library, deployment code and installers are maintained separately.

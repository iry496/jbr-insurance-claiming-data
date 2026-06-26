# Replication Data: Coverage, Self-Regulation, and Post-Purchase Service Use

This repository contains the dataset supporting the article:

> **Coverage, Self-Regulation, and Post-Purchase Service Use: A Staged Account of Insurance Claiming**
> Shi-jie Jiang (Ningbo University of Technology) and Iris Yang (California State University, Los Angeles, *corresponding author*).
> Submitted to the *Journal of Business Research*.

## Overview

The data combine **survey responses and matched administrative records for 910 insurance policyholders in Taiwan**. They are used to examine how insurance coverage relates to post-purchase service use (claiming), and how self-regulatory orientation (prevention focus) and moral code relate to that behavior across stages of the customer journey.

The data are **original data** collected by the authors and reported in the article.

## Files

| File | Description |
|------|-------------|
| `Data.xlsx` | The full analysis dataset (910 rows, one per policyholder). |
| `README.md` | This file, including the variable codebook below. |

## Data structure

`Data.xlsx` (sheet `Sheet1`) has two header rows: the first names the construct group, the second gives the individual variable/item code. Data begin on the third row. Survey items use a 7-point Likert response scale.

## Codebook

**Prevention focus** — self-report scale items (7-point):
`H1, H4, H7, H9, H10, H12, H13, H16, H19`

**Moral code** — self-report scale items (7-point):
`M2, M5, M8, M11, M15, M17, M18, M20`

**Coverage (X)** — insured amounts:
- `x1` — Actual-expense insured amount (實支實付投保金額)
- `x2` — Daily-benefit insured amount (日額給付投保金額)
- `x3` — Total insured amount (總保額)

**Claims (Y)** — claiming outcomes:
- Number of claims (理賠次數)
- Claim amount (理賠金額)

**Control variables**:
- Gender (性別)
- Current age (現在年齡)
- Premium (保費)
- Occupation category (職業類別)
- Policy duration / exposure (保險期間, exposure/duration)

## Privacy

The dataset contains no direct personal identifiers (no names, addresses, or policy numbers). Records are limited to survey responses and de-identified policy/claim attributes.

## Citation

If you use these data, please cite the article above. A formal citation and DOI will be added upon publication.

## License

Released for research and replication purposes. Please contact the corresponding author with questions: iyang5@calstatela.edu

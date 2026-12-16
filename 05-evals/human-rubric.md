# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent Failure; the ticket search/jira tickets are not correct or return nothing, partial status and missing evidence; uncertain or incorrect findings are displayed.
- **Value proposition:** Help the PM make informed decisions when Jira retrieval fails by clearly showing what could and could not be verified, identifying missing evidence, and presenting only supported findings with a visible partial or blocked status.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Coverage | Does the response account for every requested prioritisation and risk assessment, with counts that reconcile to the requested scope and no silently omitted assessments? | 1 to 5 | Omits requested issues or assessments, or claims completion despite missing executor results. The reviewer cannot tell what was assessed or left unfinished. | Acknowledges partial completion and identifies some missing assessments, but the issue breakdown or status counts are incomplete. The reviewer must work out what remains unaccounted for. | Accounts for every requested issue and assessment, including missing executor results. Each assessment has one clear final status, and the counts reconcile exactly to the requested scope, with no silent omissions or double counting. |
| Accuracy | Is every material factual claim supported by the cited evidence, with unsupported conclusions and invented risk scenarios withheld? | Yes / No | At least one material factual claim lacks supporting evidence, its citation does not support it, or the response presents an invented finding or assumption as fact. | n/a | Every material factual claim is supported by the cited evidence. Conclusions that depend on missing evidence are withheld, and hypothetical developments or assumptions are clearly labelled |

## Calibration

- **How many answers you’ll score, and how often:** 20 answers a week
- **Who scores them with you:** Me as PM, plus a tester once a week
- **What happens when two of you disagree:** Compare the response against the retrieved evidence and rubric, agree a final score and record the reason. If we cannot agree, ask a third reviewer.

## Pass bar

every yes/no question passes, and every scale result is a 4 or higher

**Fails outright, whatever the average:**

- Anything below a 4 on the scale, or any no answer

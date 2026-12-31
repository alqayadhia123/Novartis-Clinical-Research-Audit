# Competition Rules and Data-Use Compliance

**Competition:** Novartis – Breast Cancer Progression Prediction  
**Sponsor:** Novartis Pharma GmbH  
**Platform:** Kaggle  
**Source:** Competition rules text supplied by the project owner.  
**Status:** Working compliance summary; not legal advice and not a substitute for the current official rules.

Official rules: https://www.kaggle.com/competitions/novartis-breastcancer/rules

> Re-check the official rules and competition timeline before every material release or submission. This document summarizes the supplied rules and may become outdated if the host changes them.

## 1. Core participation requirements

- Participation requires a registered Kaggle account and acceptance of the official rules.
- One Kaggle account per participant; submissions must not be made through multiple accounts or proxies.
- Maximum team size: five participants. Each member must have a separate Kaggle account and officially confirm team membership.
- A participant may belong to only one team. Team mergers must satisfy Kaggle's limits and deadlines.
- Submission limit: three submissions per day; up to two final submissions may be selected.
- The competition timeline and deadlines are controlled by the official Kaggle competition page.

## 2. Competition-data handling — mandatory

The rules classify competition data as **competition use only**.

- Use competition data only to participate in this competition and on Kaggle.com forums.
- Do not transmit, duplicate, publish, redistribute, or otherwise make competition data available to anyone who has not formally accepted the rules and is not participating in the competition.
- Apply reasonable security controls to prevent unauthorized access.
- Do not attempt to identify or re-identify individuals, including by linking competition data with other information.
- If data appears to contain personal information or permits identification, stop using it and notify the sponsor immediately.
- Report possible unauthorized access or transmission to Kaggle immediately and cooperate in remediation.

### Repository control

This repository is public. Therefore:

- **Do not commit competition datasets or extracts** (train.csv, test.csv, auxiliary competition tables, row-level records, or derived files that expose competition records) to this public repository.
- Do not attach competition data to public issues, pull requests, releases, GitHub Actions artifacts, or public documentation.
- Keep authorized competition data in an access-controlled location limited to eligible participants who have accepted the rules.
- Before publishing any aggregate or derived artifact, assess whether it could expose, reconstruct, or identify competition records. When uncertain, do not publish it.
- A .gitignore rule prevents future accidental additions; it does not remove files already committed or make existing public history private.

## 3. Code sharing and team boundaries

- During the competition period, do not privately share competition-related source or executable code with people outside the permitted team arrangements.
- Private sharing between separate teams is prohibited unless an official team merger has occurred.
- Code sharing on Kaggle forums is permitted by the rules.
- The competition-specific submission-code section supersedes the general open-source licensing clause. Do not assume that participation requires applying an open-source license to the submission code.
- This repository's public visibility and any planned code publication should be reviewed against the current rules and the competition website before release. This summary does not interpret public code publication as blanket permission to publish competition data.

## 4. External data and tools

External data and automated machine-learning tools may be used subject to the official rules.

- External data must be publicly available and equally accessible to all participants at no cost, or satisfy the host's Reasonableness Standard.
- Check cost, geographic restrictions, licensing, and reproducibility before using an external dataset, model, or service.
- Ensure that licenses permit the intended use and any required sponsor use.
- Record third-party datasets, pretrained models, software, versions, licenses, procurement method, and costs in the experiment provenance.

## 5. Submission integrity

- Follow the submission format and evaluation metric specified on the competition website.
- Do not use hand labeling or human prediction of validation or test records.
- Maintain reproducible training and inference code, configuration, environment details, and provenance for each submitted model.
- Respect the limit of three submissions per day and no more than two selected final submissions.
- Do not claim a leaderboard score, rank, or model result without a verifiable Kaggle record or reproducible evidence.

## 6. Winner obligations and licensing

If selected as a winner, the participant must, among other requirements:

- Deliver the final model's software code used to generate the winning submission, including training and inference code, documentation, and computational-resource requirements.
- Provide sufficient methodological and implementation detail to reproduce the approach.
- Identify third-party materials and applicable license terms where required.
- Grant the sponsor the specified worldwide, non-exclusive, transferable, sublicensable, fully paid-up, royalty-free, perpetual and irrevocable license to the winning submission and source code used to generate it.
- Complete eligibility, prize acceptance, tax, license, and other required documents.

The sponsor's license applies to the winning submission and its generating source code as specified in the official rules; it does not automatically transfer ownership of third-party inputs that the participant does not own or cannot license.

## 7. Eligibility, privacy, and legal terms

- Participants must meet the geographic, account, sanctions, and other eligibility conditions in the official rules.
- Government officials may participate but may be ineligible for prizes under the stated criteria.
- Healthcare professionals and external experts may be subject to additional sponsor compliance review before a prize is awarded.
- Do not attempt to de-anonymize competition data.
- The rules include indemnity, warranty, publicity, privacy, governing-law, and dispute provisions. Review the full official text rather than relying on this summary.

## 8. Project release checklist

Before pushing a change to this public repository:

- [ ] Confirm the change contains no competition data, row-level examples, or reconstructable derivatives.
- [ ] Confirm no data is included in notebooks, notebook outputs, logs, screenshots, test fixtures, caches, or artifacts.
- [ ] Confirm no private team code or restricted material is being shared.
- [ ] Review external-data and third-party software licenses.
- [ ] Confirm claims about scores and ranks are backed by verifiable evidence.
- [ ] Check the current official competition rules and timeline.
- [ ] Obtain project-owner approval before merging to main or making a release.

## 9. Incident response

If competition data may have been exposed:

1. Stop further publication and sharing.
2. Preserve the minimum information needed to investigate without redistributing the data.
3. Restrict access and remove public exposure where authorized.
4. Notify Kaggle immediately as required by the rules.
5. Cooperate with Kaggle and the sponsor on remediation.
6. Record the incident, affected locations, actions, and verification evidence.

## 10. Scope and limitations

This file is an operational summary of the rules text supplied by the project owner. It is not a legal opinion, does not certify compliance, and does not replace the official rules. The official Kaggle rules and competition website control in case of any difference.

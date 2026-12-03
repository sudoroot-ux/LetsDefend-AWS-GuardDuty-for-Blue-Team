# AWS GuardDuty for Blue Team

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/cloud-security/aws-guardduty). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Cloud detection and triage. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_AWS_GuardDuty_for_Blue_Team_Writeup.pdf)

## Executive summary

The report records a low-severity (2) SSH password-guessing finding in us-east-1, targeting an m3.xlarge instance. The source is recorded as 198.51.100.0 (a documentation-range address).

## Scope and evidence

- Evidence source: GuardDuty JSON finding; terminal screenshots.
- Original report: linked above; preserved unchanged.

## Investigation approach

Parse the finding JSON; inspect the finding type, severity, resource and network action; correlate the fields before assigning an incident verdict.

## Defensive interpretation

A finding is not proof of successful authentication. Correlate with SSH authentication logs, VPC Flow Logs and instance activity before containment.

## Limitations and confidence

Original JSON unavailable; reported SHA-256 was not independently recomputed. Q2 platform acceptance is unverified.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.

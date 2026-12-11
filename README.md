[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSecurity

**Independent testing, quality verification and cybersecurity workspace for Human-Centered Computing (HCC).**

## What is NextSecurity?

NextSecurity is the independent verification and security module of NextLife, serving all HCC projects. It is the canonical workspace for test and security specialists assigned by NextDeveloper. Human, AI and hybrid actors conduct authorized functional, integration, regression, performance, accessibility and security assessments here. Its purpose is to protect people, their rights, data and the reliability of systems, not just to increase test counts.

**Status: founding documentation workspace, private.** No running service, scanning automation, production access, enforced gates or verified project security is implied.

## Standards and project structure

- Each project has its own top-level folder named after its canonical project or module ID. Create it when an authorized assessment begins, register it here and maintain all subsequent assessment revisions there. Never create a new folder merely for a new test run.
- Use [project assessment template](templates/ASSESSMENT.md) and [verification standards](STANDARDS.md). Keep the root README for definition, standards and project navigation; do not combine project records into one report.
- Store plans, approved test boundaries, sanitized evidence references, findings, remediation status and exact tested revisions. Store sensitive evidence only in a separately approved restricted channel, never in ordinary Git history.
- Executable tests, fixes and product-specific configuration belong to the relevant product's independent repository. NextSecurity links exact tested artifacts and results, not copies of product source.
- NextRoadmap owns analysis and plans; NextDeveloper owns coordination and task assignments; NextSecurity conducts authorized tests and security assessments; NextAudit independently verifies evidence and conflicts; NextLog records operational events; NextMonitor monitors service health; NextResult assesses actual human benefit. Human approvers retain decision authority.

## Workflow

Read HCC standards and the relevant project's reviewed NextRoadmap analysis. Define scoped test assets, permissions, data restrictions, independent reviewer, baseline, acceptance checks and risk. Execute only after authorization. Record exact artifact revisions, tools, results, limitations, findings and remediation. Provide evidence to NextAudit; unresolved critical rights or security risks block approval. No self-approval or automatic release after AI review.

## Project workspaces

No project assessment has been initiated yet. New authorized assessments will create individual project directories using the template.

## Shared policy

[HCC Security Policy](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md) · [Engineering standards](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) · [NextDeveloper](https://github.com/human-centered-computing/nextdeveloper).

English is canonical. Software intended for future public release follows HCC's artifact-specific licensing review and AGPL-3.0 default for organization-owned software; this private founding documentation makes no release or license grant claim.

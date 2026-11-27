# NextSecurity assessment standards

## Scope and authorization
Each assessment requires an accountable human, stable project/assessment/task IDs, permitted assets and environments, exact revision, classification, authorized methods, budget, stop conditions and independent review. Prefer synthetic, isolated environments. Do not scan or test assets beyond explicit authorization, attempt production access, expose personal data, publish vulnerability details, or collect secrets.

## Test dimensions
- Functional, integration, contract, regression and negative-case checks.
- Performance, reliability, recovery and resource use against declared baselines.
- Accessibility, localization and usable error handling for affected people.
- Threat analysis, least privilege, authentication/authorization boundaries and sensitive-data handling.
- Source/dependency/container checks, SBOM, provenance, license and privacy review.
- AI-specific data egress, trust boundaries, inappropriate tool use and meaningful human oversight where applicable.

Choose relevant tools and checks by language and risk; record exact versions and commands safely. Candidates include Trivy, Syft, Grype, Gitleaks, OWASP Dependency-Check and ZAP in authorized isolated environments. Verify license and current maintenance before selection. Do not equate tool output with proof of safety.

## Evidence, ownership and review
Test specialist and security specialist assignments can be human, AI or hybrid. Keep author/executor, independent verifier and human approver distinct. Each result records artifact revision, environment, expected/observed result, limitations, uncertainty, evidence link, and human/AI attribution. Preserve corrections and retest after changes; stale evidence does not authorize release. Severity and remediation must reflect human harm and exposure, not aggregate score. Report unknown and untested cases explicitly. Keep confidential artifacts in protected evidence storage; ordinary Git records only reference approved sanitized metadata. NextAudit independently verifies review evidence; NextResult evaluates real benefit. No automatic approval.

## Project folders
Use a canonical project directory and [assessment template](templates/ASSESSMENT.md), with separate topic/run files as needed. Update the same directory; preserve historical findings. Product code, executable tests and patches remain in the independent project repository. Link the exact revision, not a moving branch alone.

## Acceptance
Define positive and denied behaviors before work, verify actual outcomes and adverse impacts, assess risk and remediation time, confirm independent review, and require accountable human approval before deployment/release. Block on unresolved serious risks, missing authority, unsafe data handling or missing required evidence.

# MediSecure Security Risk Assessment
**Project 6 · Fictional healthcare case study · December 2026**

## Executive summary

MediSecure Health Systems is a fictional healthcare organization that provides outpatient and emergency care, diagnostics, and telehealth. This assessment covers three outpatient clinics that depend on a shared electronic health record (EHR), staff email, and EHR backups. The biggest business risk is a prolonged EHR outage after ransomware. The scenario assumes MediSecure has a business continuity plan and takes nightly backups. The clinics still need to demonstrate that they can restore usable patient records and resume care within an acceptable time. Staff email compromise is the next priority because incomplete multifactor authentication (MFA) creates an opportunity for unauthorized access to sensitive communications or impersonation.

**Decision requested.** Assign the IT manager and clinical operations director to demonstrate a clean EHR restore within 30 days. In parallel, have the identity administrator close MFA gaps, starting with privileged and remote access accounts. Have clinic leadership review the evidence before accepting any remaining high risk.

## Scope and assumptions

- **In scope:** Shared EHR, staff email, EHR backups, and the administrative identities and logs supporting those systems.
- **Assessment horizon:** A 12-month period for the three outpatient clinics in scope.
- **Out of scope:** Medical devices, billing systems, and supplier security reviews. EHR vendor participation in a restore is a dependency.
- **Evidence basis:** Fictional scenario assumptions. No systems were accessed or tested. Proposed controls and residual scores are targets pending validation.

## Scoring

Score likelihood and impact from 1 to 5, then multiply. Baseline scores account for the controls assumed to exist today. Residual scores estimate the effect of the proposed controls once implemented and verified.

| Score | Likelihood over 12 months | Business impact |
|---|---|---|
| 1 | Rare under the stated conditions | Negligible interruption or exposure |
| 2 | Unlikely with effective controls in place | Limited disruption handled by one team |
| 3 | Plausible with an identifiable control gap | Material disruption or limited sensitive-data exposure |
| 4 | Likely given recurring exposure and weak controls | Major disruption or significant sensitive-data exposure |
| 5 | Almost certain given persistent or recurring events | Severe, sustained disruption to care across clinics |

**Lab thresholds.** 1–4 Low, 5–9 Moderate, 10–16 High, 17–25 Critical. Rank by baseline score, then by impact when scores tie. An untested backup increases the expected impact of an outage. Ransomware likelihood is scored separately using exposure and endpoint protection assumptions.

## Risk register

| Rank / ID | Risk and assumed conditions | Baseline and rationale | Proposed treatment and owner | Target residual |
|---|---|---|---|---|
| 1 / R-02 | **Ransomware disrupts the EHR.** Assume email and endpoints provide possible entry points, endpoint protections are uneven, backups run nightly, and no restore has been tested. Staff could lose timely access to clinical records and switch to manual workflows. | **4 × 5 = 20 Critical.** Shared EHR dependency makes prolonged downtime a risk to all three clinics. | IT manager and clinical operations director. Isolate backup copies and their administrative access, close endpoint protection gaps, and exercise restoration and clinic downtime procedures. **PR.DS, PR.IR, RC.RP** | **3 × 3 = 9 Moderate** |
| 2 / R-01 | **Phishing leads to staff email compromise.** External emails are routine, MFA coverage is incomplete, and some mailboxes contain sensitive patient communications. A compromised account could expose messages or impersonate staff. | **4 × 4 = 16 High.** Staff face repeated phishing exposure and uneven account protections. | Identity administrator. Enforce phishing-resistant MFA and provide a simple reporting channel with a triage procedure. **PR.AA, PR.AT, RS.MA** | **2 × 4 = 8 Moderate** |
| 3 / R-03 | **Former staff retain EHR access.** Assume account removal relies on a manual ticket with no reconciliation. An active account could be used to view patient records after employment ends. | **3 × 4 = 12 High.** A manual handoff can miss departures, and the EHR contains sensitive records. | HR and EHR administrator. Remove access by the effective separation time for planned departures. Revoke sessions and reconcile active accounts against the staff roster. **PR.AA, GV.RR** | **1 × 4 = 4 Low** |
| 4 / R-04 | **Abnormal email or EHR activity goes unnoticed.** Assume logs exist but reviews are ad hoc. Delayed detection could lengthen unauthorized access and increase exposure. | **3 × 3 = 9 Moderate.** Existing logs help after discovery, while irregular review leaves a detection gap. | Security operations lead. Centralize key sign-in and audit events, route alerts to a named queue, and test analyst response. **DE.CM, DE.AE, RS.MA** | **2 × 3 = 6 Moderate** |

R-01 concerns how access is gained. R-04 concerns how long abnormal activity can go unnoticed. These risks can occur together, so their scores are assessed individually and never added to produce an overall score.

## Prioritized remediation and verification

| Due from approval | Action | Completion evidence |
|---|---|---|
| **Days 0–7** | Assign owners. Restrict access to backup administration. Review endpoint protection coverage. Start phishing-resistant MFA enrollment for privileged and remote access accounts. | Named owners in the register, backup access review, endpoint coverage report, and MFA enrollment report. |
| **By Day 30** | Restore the EHR from an isolated backup into an isolated environment and walk clinic staff through downtime procedures. Enforce phishing-resistant MFA for in-scope staff email accounts and test the phishing reporting queue. Close endpoint protection gaps and verify that backup administration uses separate, restricted access. | Timestamped restore record showing data integrity and usable clinical workflows. Proposed targets are **8 hours maximum to restore service (RTO)** and **24 hours maximum data loss (RPO)**, subject to clinical approval. Verify MFA enforcement with a test account, submit a simulated phishing report, check endpoint coverage and backup access records, and review exceptions. |
| **By Day 60** | Reconcile accounts and test offboarding. Centralize priority logs and test alert routing. | A simulated departure shows that access was removed and active sessions revoked within the required window. Sample email and EHR events arrive in the monitoring queue and generate a ticket for review. |
| **By Day 90** | Review remaining risk with leadership, approve or escalate exceptions, and schedule quarterly restore and access reviews. | Signed risk decisions with named owners, evidence links, target dates, and a date to revisit each exception. |

If a test misses its target, leave the risk open, document the failure and corrective action, and retest. Lower a score only after the owner provides evidence that supports the change. Escalate High and Critical residual risks to clinic leadership for a treatment or time-limited acceptance decision.

## How the coursework informed this assessment

| Source | Contribution |
|---|---|
| *Business Profile of MediSecure Health Systems* | Business context, key stakeholders, and the relationship between EHR availability and patient care. |
| *Operational Compliance and Risk Assessment* | Candidate threats and control gaps, including ransomware, phishing, and exposure of sensitive patient information. |
| *Evaluating and Applying Risk Management Methodologies for MediSecure Health Systems* | Rationale for qualitative scoring, comparing treatment options, and communicating decisions to leadership. |
| *Business Continuity Plan — Phase 1* | EHR ransomware scenario, clinical downtime, and recovery planning. |

The source documents describe a broader fictional healthcare organization. The clinic scope and control assumptions here define the baseline for this exercise. Coursework scan results and estimated losses were excluded from the scoring because they do not establish conditions at these clinics.

## Framework reference

The control mappings use NIST CSF 2.0 categories. The framework's Risk Assessment category (ID.RA) guides the process for recording, prioritizing, and tracking risks. The scoring scale, deadlines, and recovery targets are specific to this case study. [NIST Cybersecurity Framework 2.0, Appendix A](https://doi.org/10.6028/NIST.CSWP.29)

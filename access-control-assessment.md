
# Security Control Assessment — Account Management

**Project:** SSP & POA&M — Security Compliance Portfolio  
**Environment:** Fictional federal contractor  
**Assessment Type:** Simulated NIST SP 800-53 security-control assessment  
**Status:** Draft — Analyst Review Required

## 1. System Overview

A fictional federal contractor maintains an internal information system containing organizational records. The system uses individual user accounts to control access to information and applications.

## 2. Observed Finding

During a simulated quarterly review, several former employees were identified with active system accounts approximately six months after their employment ended.

**Observed deficiency:** Accounts remained enabled after employee termination.  
**Confirmed unauthorized access:** Not established.

## 3. Applicable Security Controls

- **NIST SP 800-53 AC-2 — Account Management:** Account lifecycle management, including disabling accounts when no longer required.
- **NIST SP 800-53 PS-4 — Personnel Termination:** Security-related actions when employment ends.
- **NIST SP 800-53 AU-6 — Audit Record Review, Analysis, and Reporting:** Review of relevant audit records for indications requiring investigation.

## 4. Evidence to Obtain

To determine scope, cause, and potential impact, the assessment will request:

- A list of active accounts and their associated employment status.
- Termination dates and account-deactivation records.
- Relevant authentication and access logs.
- Existing account-management and employee-offboarding procedures.
- Records of previous access reviews or exceptions.


## 5. Analyst Risk Assessment

**Initial risk rating:** Insufficient evidence to assign a defensible severity rating.

**Likelihood:** Undetermined. The accounts remain enabled, creating a potential opportunity for unauthorized access. However, account privileges, remote accessibility, authentication safeguards, and post-termination activity have not been verified.

**Impact:** Undetermined. Potential consequences depend on the sensitivity of the information accessible through the accounts, the systems involved, and the permissions assigned.

**Analyst assessment:** The continued existence of active accounts belonging to former employees demonstrates an account-management deficiency requiring timely investigation and containment. The available evidence does not establish that unauthorized access occurred or support a reliable Low, Moderate, or High risk classification.

**Additional evidence required:**
- Account privileges, group membership, and accessible systems.
- Authentication and access logs covering the period after termination.
- Remote-access capabilities and multifactor authentication requirements.
- Sensitivity and business importance of potentially accessible information.
- Account-deactivation procedures and employment termination records.

**Recommended disposition:** Escalate the finding to the appropriate system owner and security personnel for prompt investigation and account containment. Assign a provisional risk rating after reviewing the additional evidence, documenting the rationale and any remaining uncertainties.



## 6. Recommended Corrective Actions

### 6.1 Immediate Containment

**Objective:** Reduce the risk of unauthorized access while preserving evidence for investigation.

- Coordinate with authorized IT and security personnel to promptly disable accounts associated with terminated employees, after verifying account ownership and employment status.
- Preserve relevant authentication and system access logs before routine retention or cleanup processes remove potentially useful evidence.
- Generate and review account activity reports covering the six months following employee termination to identify successful and unsuccessful authentication attempts.
- Investigate any unusual post-termination account activity and escalate potential security incidents through established procedures.

**Expected outcome:** Unnecessary account access is restricted, relevant evidence is preserved, and potential unauthorized activity is identified for further investigation.

### 6.2 Root-Cause Investigation

**Objective:** Determine why employee accounts remained active and identify deficiencies in the offboarding process.

- Review existing employee termination and account-deactivation policies, procedures, and checklists.
- Determine whether Human Resources, IT, security personnel, and departmental supervisors have clearly assigned responsibilities during employee offboarding.
- Examine how termination notifications are communicated between departments and whether account-deactivation tasks are acknowledged and completed.
- Identify whether completed offboarding checklists are submitted to an accountable individual or department for verification and oversight.
- Compare employee termination dates with account-deactivation records to identify failures, delays, or recurring patterns.
- Determine whether the deficiency resulted from inadequate procedures, communication failures, unclear ownership, or noncompliance with established requirements.

**Expected outcome:** The organization identifies the underlying control failure and determines which procedural or technical improvements are necessary.

### 6.3 Long-Term Prevention

**Objective:** Establish consistent, accountable, and verifiable employee access-management procedures.

- Maintain standardized onboarding and offboarding checklists identifying required tasks for each participating department.
- Assign responsibility and completion deadlines for disabling accounts, revoking privileges, recovering access credentials, and confirming termination-related security actions.
- Require documented verification that applicable offboarding tasks have been completed.
- Establish centralized oversight to confirm that employee termination procedures are followed and unresolved tasks are escalated.
- Conduct periodic account reviews comparing active system accounts against current employment records.
- Retain completed checklists and account-deactivation evidence according to organizational recordkeeping requirements.

**Expected outcome:** Employee access is managed through a documented and repeatable process with clear ownership, verification, and ongoing monitoring.

### 6.4 Corrective Action Tracking

Document each corrective action in the Plan of Action & Milestones (POA&M), including:

- Identified deficiency and applicable security controls.
- Responsible department or system owner.
- Required remediation actions.
- Target completion dates and milestones.
- Current status and outstanding issues.
- Supporting evidence demonstrating completed remediation.
- Verification and approval of closure by authorized personnel.

**Closure criteria:** The affected accounts have been appropriately disabled, relevant activity has been investigated, the root cause has been documented, and corrective measures have been implemented and verified.

**Assessment status:** Recommended actions are proposed for the simulated scenario. No actual organizational remediation has been performed.


## 7. Verification and Closure

The finding should not be marked resolved solely because remediation is scheduled. Closure requires documented verification that corrective actions were completed and the relevant deficiency was addressed.

## 8. Assessment Limitations

This is a simulated educational case study. No actual organization, employee account, vulnerability scan, or security incident was investigated. Conclusions are limited to the fictional scenario and stated assumptions.

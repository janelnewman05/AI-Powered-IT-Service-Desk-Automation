# Business and Technical Requirements Document

**Project:** AI-Powered IT Service Desk & Cybersecurity Automation  
**Organization:** SecureFuture Technologies (Simulated Enterprise)  
**Author:** Janel Newman  
**Version:** 1.0  
**Date:** November 30, 2026

## 1. Business Requirements

| ID | Requirement | Priority |
|---|---|---|
| BR-001 | Automate IT support ticket classification | High |
| BR-002 | Improve incident response efficiency | High |
| BR-003 | Identify potential cybersecurity incidents | Critical |
| BR-004 | Reduce repetitive manual processes | High |
| BR-005 | Provide operational performance reporting | Medium |
| BR-006 | Maintain incident tracking and accountability | High |

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-001 | Accept and process incoming IT support tickets |
| FR-002 | Classify tickets using machine learning |
| FR-003 | Assign incident priority automatically |
| FR-004 | Route tickets to appropriate support teams |
| FR-005 | Identify suspicious security-related activity |
| FR-006 | Escalate potential cybersecurity incidents for human review |
| FR-007 | Generate incident activity logs |
| FR-008 | Display operational metrics through a dashboard |
| FR-009 | Route low-confidence predictions for manual classification |

## 3. Technical Requirements

- Python 3 development environment.
- Pandas for data processing and analysis.
- Scikit-learn for machine learning.
- CSV or JSON for synthetic ticket storage.
- Splunk for simulated security event monitoring.
- Power BI for dashboard development.
- GitHub for version control, documentation, and project tracking.

## 4. Ticket Classification Categories

- Password Reset
- Account Lockout
- Network Connectivity
- Hardware Support
- Software Support
- VPN Access
- Access Request
- Phishing Attempt
- Suspicious Login Activity
- Malware Alert

## 5. Incident Priority Matrix

| Priority | Severity | Example |
|---|---|---|
| P1 | Critical | Suspected active malware infection |
| P2 | High | Suspicious login or phishing attempt |
| P3 | Medium | VPN or network connectivity issue |
| P4 | Low | Routine password reset or software request |

Priority assignments may be adjusted based on business impact and urgency.

## 6. Non-Functional Requirements

- Maintain readable and modular Python code.
- Protect sensitive information.
- Use synthetic data exclusively.
- Maintain consistent incident logging.
- Support reproducible testing.
- Provide clear system documentation.
- Require human approval for security-sensitive actions.

## 7. Key Performance Indicators

- Ticket classification accuracy.
- Security incident detection rate.
- False-positive rate.
- Average ticket-processing time.
- Ticket volume by category.
- Incident distribution by priority.
- Automated routing success rate.

## 8. Acceptance Criteria

- The system successfully processes synthetic IT support tickets.
- Ticket classification achieves a target accuracy of at least 85% on held-out test data.
- At least 90% of simulated security incidents are correctly escalated.
- Incident logs are generated successfully.
- Operational metrics are available for reporting.
- Technical documentation supports reproducibility.

All performance targets must be validated during system testing.

## 9. Project Constraints

- Independent portfolio development.
- Simulated enterprise environment.
- No production system access.
- No real employee or customer information.
- Proposed completion date of December 13, 2026.

## 10. Requirements Approval

**Project Lead:** Janel Newman  
**Status:** Initial requirements baseline  
**Version:** 1.0

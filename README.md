# Project 01: Entra ID Adaptive Risk Perimeter

## 1. Project Objective
Implement an automated, risk-based access control perimeter within Microsoft Entra ID. The architecture enforces real-time security controls based on active session and credential threat telemetry to protect identities without impacting standard daily workflows.

## 2. Policy Configuration
The deployment consists of two automated policies targeting specific threat vectors:

### User Risk Policy (Credential Level)
*   **Target:** Alex Wilson
*   **Condition:** User Risk = Medium or High
*   **Control:** Require secure password change via self-service remediation.
*   **Goal:** Automatically kill active sessions and remediate leaked or cracked credentials.

### Sign-In Risk Policy (Session Level)
*   **Target:** Alex Wilson
*   **Condition:** Sign-In Risk = Medium or High
*   **Control:** Require Multi-Factor Authentication (MFA).
*   **Goal:** Intercept suspicious sign-in behavior (e.g., anonymous proxies, strange locations) with a step-up challenge.

## 3. Simulation & Validation Results
We validated the rule routing using the built-in simulator engine to trace exactly how the backend handles traffic:

*   **Scenario A (Safe Login):** No risk signals detected. The simulator confirmed that the risk traps remained silent, allowing standard access.
*   **Scenario B (Session Threat):** Sign-in risk set to Medium. The simulator successfully verified that the `Sign-In Risk Policy` triggered, requiring an immediate MFA challenge.
*   **Scenario C (Account Threat):** User risk set to High. The simulator successfully verified that the `User Risk Policy` triggered, forcing a mandatory password reset.

## 4. Monitoring & Response Operations
*   **Alerting:** Configuration verified. The directory is set to email Global Administrators the moment any account transitions into a verified High risk state.
*   **Incident Management:** Real-world threat vectors accumulate in the **Risky users** console, allowing administrators to manually dismiss false positives or flag a total account compromise.
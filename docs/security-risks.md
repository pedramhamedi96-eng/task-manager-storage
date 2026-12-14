# Security Risks and Mitigations

This document identifies five security risks in the Task Manager system and provides solutions for each risk.

## 1. Unauthorized Access

**Risk:** Unauthorized users may access private tasks or project information.

**Mitigation:** Implement authentication and role-based access control (RBAC).

## 2. SQL Injection

**Risk:** Attackers may exploit unsafe database queries to access or modify sensitive data.

**Mitigation:** Use parameterized queries and validate user inputs.

## 3. Weak Passwords

**Risk:** Weak passwords may allow attackers to gain access to user accounts.

**Mitigation:** Enforce strong password policies and securely hash passwords.

## 4. Data Leakage

**Risk:** Sensitive user or project information may be exposed to unauthorized users.

**Mitigation:** Apply proper access restrictions and encrypt sensitive data.

## 5. Session Hijacking

**Risk:** Attackers may misuse stolen session information to access user accounts.

**Mitigation:** Use secure session management, HTTPS, and session expiration.

## Conclusion

Applying these security measures helps protect user accounts, project data, and the overall Task Manager system.

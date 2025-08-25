# Hands-On IAM Workshop — Okta & Salesforce Integration

##  Overview
This document summarizes my learnings from a hands-on IAM workshop where I practiced integrating **Okta** with **Salesforce** using **SAML-based SSO**.  
The session covered key identity and access management (IAM) tasks, including user creation, group management, application assignments, SSO configuration, testing, and log analysis.

---

##  Key Learnings

### 1. Creating Users in Okta 
- Learned how to manually **create users** in the Okta dashboard.
- Explored mandatory fields such as:
  - First name, last name, username, and email.
  - Assigning users to groups during creation.
- Understood the concept of **user lifecycle states** (e.g., staged, active, suspended).

---

### 2. Creating Groups in Okta 
- Learned how to **create and manage groups** for role-based access control (RBAC).
- Groups help simplify app provisioning by assigning permissions to a set of users at once.
- Example use cases:
  - "Salesforce Admins" group for admin-level access.
  - "Salesforce Users" group for standard end-user access.

---

### 3. Configuring Salesforce SSO using SAML 
- Walked through setting up **Single Sign-On (SSO)** between Okta and Salesforce.
- Key steps included:
  - Adding Salesforce as an application in Okta.
  - Configuring **SAML 2.0** settings:
    - **SSO URL** and **Entity ID** provided by Salesforce.
- Understood how SAML enables seamless authentication between Okta (IdP) and Salesforce (SP).

---

### 4. Assigning an Application to a Group 
- Learned how to **assign Salesforce** to Okta groups instead of individual users.
- Benefits of group-based app assignment:
  - Simplifies onboarding/offboarding.
  - Ensures consistent access policies for all group members.
- Example:
  - Assigning the "Salesforce Users" group to the Salesforce app.

---

### 5. Testing and Troubleshooting SSO 
- Learned how to test SSO after configuration:
  - Logging in via Okta to access Salesforce.
  - Validating successful redirects and authentication.
- Troubleshooting techniques:
  - Checking **SAML response assertions**.
  - Ensuring correct attribute mappings.
  - Reviewing Okta and Salesforce error messages.

---

### 6. Looking for Logs 
- Learned how to locate and analyze **Okta system logs**:
  - Check login attempts, SAML assertions, and app assignment events.
  - Filter logs by user, application, or error type.
- Useful for auditing, troubleshooting failed SSO attempts, and verifying correct user provisioning.

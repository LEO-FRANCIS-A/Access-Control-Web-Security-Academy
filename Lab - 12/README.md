# Lab 12: Multi-step Process with No Access Control on One Step

<p align="center">
  <img src="https://img.shields.io/badge/Difficulty-PRACTITIONER-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-SOLVED-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Category-Access%20Control-blue?style=for-the-badge" />
</p>

---

## 📌 Lab Overview

This lab demonstrates a **Broken Access Control** vulnerability in a multi-step administrative process.

The application contains an admin panel that allows administrators to modify user roles, including upgrading normal users to administrator privileges.

However, the application does not properly enforce access control across every step of this process. Although the initial administrative functionality is restricted, one of the subsequent steps fails to verify whether the user performing the operation has administrator privileges.

As a result, a normal authenticated user can bypass the intended restrictions by directly accessing the vulnerable endpoint and modifying the request parameters.

### 🎯 Objective

Log in using the credentials `wiener:peter` and exploit the missing access control on one step of the role-changing process to promote the `wiener` account to administrator.

### 🔑 Lab Credentials

| Username | Password | Role |
|---|---|---|
| administrator | admin | Administrator |
| wiener | peter | Normal User |

---

## 🛠️ Exploitation Steps

### 1. Understanding the Administrative Functionality

First, I examined the lab's administrative functionality by logging in with the provided administrator credentials:

- **Username:** `administrator`
- **Password:** `admin`

Inside the admin panel, I observed the functionality for upgrading and downgrading user roles.

The application allowed administrators to select a user and upgrade their role.

I selected the user `carlos` and initiated the upgrade process to understand how the application handled role modifications.

**Screenshot – Admin Role Management Interface**

![Admin Role Management](./screenshots/01-admin-role-management.png)

### 2. Intercepting and Analyzing the Request Using Burp Suite

I enabled Burp Suite Proxy and intercepted the request generated when upgrading the user `carlos`.

The request revealed the following parameters:

```http
action=upgrade&confirmed=true&username=carlos
```

The application used the following parameters:

- `action=upgrade` – Specifies that the user's role should be upgraded.
- `confirmed=true` – Indicates that the role change has been confirmed.
- `username=carlos` – Identifies the account whose role should be modified.

I also observed that the application used the `/admin-roles` endpoint to process the role change.

### 3. Identifying the Vulnerable Step

After analyzing the request, I noticed that the role-changing operation involved multiple steps.

The application initially displayed a confirmation page before completing the role modification.

However, the subsequent request did not appear to enforce the same administrator-level access control as the initial administrative functionality.

This indicated that the application was checking authorization inconsistently across the different steps of the process.

**Screenshot – Role Upgrade Confirmation Page**

![Role Upgrade Confirmation](./screenshots/02-role-upgrade-confirmation.png)

### 4. Exploiting the Missing Access Control

Next, I logged out of the administrator account and authenticated using the normal user credentials:

- **Username:** `wiener`
- **Password:** `peter`

I then constructed a request targeting the vulnerable endpoint, replacing the administrator's intended target with my own username.

The modified request was:

```http
GET /admin-roles?username=wiener&action=upgrade&confirmed=true HTTP/2
```

I also replaced the administrator's session cookie with my own authenticated `wiener` session cookie.

This was important because I wanted to verify whether the application would allow a normal user to execute the administrative operation using their own session.

I forwarded the modified request through Burp Suite Repeater.

**Screenshot – Modified GET Request in Burp Suite Repeater**

![Modified GET Request](./screenshots/03-modified-get-request.png)

### 5. Testing the POST Request

I also examined the POST-based request to understand how the application handled the same role-changing operation.

The request contained the following parameters:

```http
POST /admin-roles HTTP/2

action=upgrade&confirmed=true&username=carlos
```

The request demonstrated that the application processed the role-changing operation through the same administrative endpoint.

The server returned a `302 Found` response and redirected the client to `/admin`.

**Screenshot – POST Request in Burp Suite Repeater**

![POST Request](./screenshots/04-post-request.png)

### 6. Verifying Successful Privilege Escalation

The application processed the modified request without properly verifying whether the authenticated user had administrator privileges.

As a result, my `wiener` account was successfully upgraded from a normal user to an administrator.

This demonstrated that the application failed to enforce authorization on the final step of its multi-step role-changing process.

**Lab Status: SOLVED**

---

## 🔍 Vulnerability Analysis

### Broken Access Control

Broken Access Control occurs when an application fails to enforce the restrictions that determine which authenticated users are allowed to access specific resources or perform particular actions.

In this lab, the application failed to consistently enforce authorization across all steps of a multi-step administrative operation.

Even though the initial administrative functionality was protected, the subsequent role-changing endpoint did not independently verify whether the authenticated user had administrator privileges.

An attacker with a normal authenticated account could therefore directly construct and submit the final request, bypassing the intended administrative restrictions.

### Root Cause

The primary security issue was the absence of proper server-side authorization checks on one step of the multi-step role-changing process.

The application relied on the initial administrative access restrictions but failed to independently validate permissions when processing the subsequent request.

### Security Impact

If exploited in a real-world application, this vulnerability could allow an ordinary user to:

- Escalate their privileges to administrator.
- Gain access to restricted administrative functionality.
- Modify other users' roles and permissions.
- Perform unauthorized administrative operations.
- Potentially compromise the security of the entire application.

---

## 🛡️ Mitigation

To prevent this vulnerability:

1. **Enforce authorization on every request:** Every sensitive endpoint must independently verify the authenticated user's permissions.

2. **Implement server-side role validation:** Never rely on frontend restrictions or previously completed authorization checks.

3. **Validate user privileges:** Verify that only authorized administrators can perform role-changing operations.

4. **Secure multi-step workflows:** Apply consistent authorization checks across every stage of sensitive operations.

5. **Follow the principle of least privilege:** Users should only have the permissions necessary to perform their intended tasks.

6. **Perform authorization testing:** Test sensitive functionality using low-privileged accounts to identify missing access control checks.

---

## 💡 Key Takeaways

1. Protecting the first step of a multi-step process does not automatically protect the remaining steps.
2. Every sensitive endpoint must independently enforce server-side authorization.
3. Confirmation pages and frontend restrictions should never be treated as security boundaries.
4. Burp Suite Repeater is useful for analyzing and testing authorization weaknesses.
5. Always test administrative functionality using low-privileged accounts.
6. Missing authorization checks on a single endpoint can result in complete privilege escalation.

---

## 🏁 Conclusion

This lab demonstrated how missing access control on a single step of a multi-step process can lead to privilege escalation.

By examining the administrator's role-changing workflow, intercepting the requests using Burp Suite, identifying the vulnerable endpoint, and replaying the modified request using my own authenticated session, I successfully bypassed the intended access restrictions and upgraded the `wiener` account to administrator.

**The most important lesson:** Authorization must be enforced on every individual server-side request, not just at the beginning of a workflow.

---

<p align="center">
  <b>Lab Status: SOLVED ✅</b>
  <br/>
  <i>PortSwigger Web Security Academy — Access Control</i>
</p>

<div align="center">

# 🛡️ Access Control Prevention

### Understanding How to Prevent Broken Access Control in Web Applications

![Web Security](https://img.shields.io/badge/Focus-Web%20Security-blue?style=for-the-badge)
![PortSwigger](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
![Learning](https://img.shields.io/badge/Approach-Hands--On-brightgreen?style=for-the-badge)

**How do we ensure that users can only access what they are authorized to access?**

This section focuses on understanding and implementing security measures that prevent Access Control vulnerabilities in web applications.

[📚 PortSwigger Prevention Guide](https://portswigger.net/web-security/access-control) • [🛡️ OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) • [🔬 OWASP Top 10](https://owasp.org/Top10/)

</div>

---

## 👋 Welcome!

Access Control vulnerabilities occur when an application fails to properly enforce restrictions on what users can access or which actions they can perform.

An application might successfully authenticate a user but still allow that user to access another person's account, modify sensitive information, or perform administrative operations.

Preventing these vulnerabilities requires more than hiding buttons or restricting access to certain pages.

**Access control must be properly designed, consistently enforced, and thoroughly tested on the server side.**

This section explores the security principles, implementation practices, and testing strategies that help developers build applications with reliable authorization mechanisms.

---

## 🧠 How to Prevent Access Control Vulnerabilities

Access Control vulnerabilities can be prevented by taking a **defense-in-depth approach** and applying the following principles.

### 1. Never Rely on Obfuscation Alone for Access Control

Obfuscation means hiding or making something difficult to discover.

For example, an application might hide its administrative functionality behind an unpredictable URL:

```http
https://example.com/admin-panel-x7k92
```

However, making an administrative URL difficult to guess does not make it secure.

An attacker might discover the URL through application source code, leaked information, browser history, or other information disclosure vulnerabilities.

**Prevention:**

- Do not treat secret URLs as an authorization mechanism.
- Enforce proper authentication and authorization checks on administrative endpoints.
- Verify the user's permissions before processing sensitive operations.
- Protect functionality even when its URL is known.

**Remember:** A hidden URL is not a substitute for access control.

### 2. Deny Access by Default

Unless a resource is intended to be publicly accessible, access should be denied by default.

This is known as the **Deny by Default** principle.

Instead of allowing access unless a restriction is explicitly defined, applications should only grant access when a valid authorization rule permits it.

For example:

```python
def access_resource(user, resource):

    if not user.is_authenticated:
        return False

    if user.has_permission(resource):
        return True

    return False
```

The example demonstrates the principle: access is granted only when the required authorization conditions are satisfied.

**Prevention:**

- Explicitly define which users can access each resource.
- Deny requests when no matching authorization rule exists.
- Ensure newly introduced functionality is protected by default.
- Fail securely if authorization rules or security configuration cannot be evaluated.

**Remember:** If access is not explicitly permitted, it should be denied.

### 3. Use a Centralized Access Control Mechanism

Wherever possible, use a single application-wide mechanism for enforcing access controls.

Implementing authorization checks independently across different parts of an application can lead to inconsistent security enforcement.

For example:

- One endpoint might correctly verify administrator privileges.
- Another endpoint might forget to perform the same check.
- A third endpoint might implement authorization incorrectly.

This creates opportunities for attackers to find and exploit inconsistent access control checks.

**Prevention:**

- Implement authorization through centralized middleware, filters, policies, or reusable authorization functions.
- Apply the same authorization mechanism across application routes and APIs.
- Avoid duplicating authorization logic throughout the codebase.
- Ensure every sensitive operation passes through the appropriate authorization checks.

Examples of technologies that support centralized enforcement include:

| Technology | Access Control Mechanism |
|---|---|
| Django | Middleware and permission systems |
| Spring Security | Security filters and authorization rules |
| ASP.NET Core | Authorization middleware and policies |
| Laravel | Middleware, gates, and policies |

**Remember:** Centralized enforcement makes authorization easier to maintain, review, and test.

### 4. Make Authorization Mandatory at the Code Level

Developers should be required to explicitly declare which users or roles are allowed to access each protected resource.

The application should deny access by default when an authorization rule has not been defined.

For example, consider an administrative endpoint:

```python
@app.route("/admin/delete-user/<user_id>")
@login_required
@require_role("admin")
def delete_user(user_id):

    # Administrative operation
    pass
```

The example illustrates how an authorization requirement can be attached directly to a protected operation.

**Prevention:**

- Define authorization requirements for every protected resource.
- Use role-based or attribute-based authorization policies where appropriate.
- Make permission checks mandatory for sensitive operations.
- Avoid relying on developers to remember authorization checks manually.
- Ensure that missing or incorrectly configured permissions result in denied access.

**Remember:** Authorization should be an explicit requirement of the code, not an optional consideration.

### 5. Thoroughly Audit and Test Access Controls

Access control mechanisms must be regularly reviewed and tested to ensure they work as intended.

An application may appear secure during normal usage but still contain authorization weaknesses that become visible when requests are modified.

Testing should verify that users cannot access resources or perform operations beyond their assigned permissions.

**Prevention:**

- Test application functionality using accounts with different privilege levels.
- Verify that unauthenticated users cannot access protected resources.
- Test whether regular users can access administrative endpoints.
- Verify that users cannot access another user's private information.
- Test authorization across different HTTP methods.
- Check whether changing request parameters affects authorization decisions.
- Test every step of multi-step operations.
- Review authorization logs and investigate suspicious access attempts.

**Remember:** Testing only the intended application workflow is not enough. Authorization must also be tested against unexpected requests.

---

## 🔐 Additional Security Best Practices

Beyond the five core principles, several additional practices strengthen access control implementation.

<details>
<summary>🔹 Enforce Authorization on Every Request</summary>

Every request to a protected resource must undergo an authorization check.

Do not assume that a user who successfully accessed one page is automatically authorized to access related endpoints.

For example, protecting `/admin` does not automatically protect:

```http
/admin/delete-user
/admin/update-user
/admin/settings
```

Each protected operation must independently enforce the appropriate authorization requirements.

This applies to:

- Normal browser requests.
- AJAX requests.
- REST API requests.
- Background operations.
- Requests using different HTTP methods.

</details>

<details>
<summary>🔹 Apply the Principle of Least Privilege</summary>

The Principle of Least Privilege states that users should receive only the minimum permissions necessary to perform their intended tasks.

For example:

| User Role | Appropriate Permissions |
|---|---|
| Guest | Access public resources. |
| Regular User | Access and modify their own account information. |
| Moderator | Perform specifically authorized moderation tasks. |
| Administrator | Manage administrative functionality. |

Avoid granting unnecessary permissions to users.

Regularly review roles and permissions, especially when users change responsibilities or no longer require privileged access.

</details>

<details>
<summary>🔹 Enforce Server-Side Authorization</summary>

Client-side restrictions must never be treated as the primary security mechanism.

For example, hiding an administrative button using JavaScript does not prevent a user from manually sending a request to the administrative endpoint.

Authorization decisions must be enforced by trusted server-side code.

The server should independently verify:

- The user's authenticated identity.
- The requested operation.
- The resource being accessed.
- The user's permissions.
- Whether the user is authorized to access that specific resource.

</details>

<details>
<summary>🔹 Validate Resource Ownership</summary>

Applications must verify that users are authorized to access the specific resources they request.

Simply checking whether a user is authenticated is not sufficient.

For example:

```http
GET /account?id=1001
```

An attacker might change the identifier:

```http
GET /account?id=1002
```

The application must verify that the requested account belongs to the authenticated user or that the user has another valid permission to access it.

Do not rely on unpredictable identifiers alone to protect resources.

</details>

<details>
<summary>🔹 Never Trust User-Controlled Authorization Data</summary>

Authorization decisions should be based on trusted server-side information.

Do not blindly trust values supplied through:

- URL parameters.
- Request bodies.
- Cookies.
- Custom HTTP headers.
- Client-side JavaScript.
- Hidden form fields.

For example, an application should not allow users to grant themselves administrator privileges by modifying:

```json
{
    "username": "wiener",
    "role": "admin"
}
```

The server must determine whether the authenticated user is authorized to modify role information.

</details>

<details>
<summary>🔹 Protect Multi-Step Processes</summary>

Applications frequently implement sensitive operations through multiple steps.

For example:

1. Open an administrative page.
2. Select a user.
3. Confirm the operation.
4. Submit the final request.

Authorization must be enforced at every stage, particularly when the final action modifies sensitive data.

Do not assume that a user has completed an authorized workflow simply because they directly accessed a later endpoint.

</details>

<details>
<summary>🔹 Log and Monitor Authorization Failures</summary>

Applications should record relevant authorization failures and monitor suspicious access patterns.

Useful security events include:

- Attempts to access administrative functionality without permission.
- Repeated requests for other users' resources.
- Unauthorized role modification attempts.
- Access to restricted API endpoints.
- Repeated authorization failures from the same account or source.

Logs should support investigation without unnecessarily exposing sensitive information.

Monitoring and alerting can help identify suspicious activity before it leads to further compromise.

</details>

<details>
<summary>🔹 Secure Application Resources and Sessions</summary>

Access control must also cover resources such as files, backups, and application metadata.

Recommended practices include:

- Disable directory listing unless explicitly required.
- Prevent public access to sensitive backup files and configuration files.
- Protect internal application resources.
- Invalidate server-side sessions after logout.
- Review session and token lifetimes.
- Revoke access when a user's permissions are removed.

</details>

---

## 🧪 Access Control Security Testing Checklist

Use the following checklist when reviewing an application's access control implementation.

| # | Security Test | Expected Secure Behavior |
|---|---|---|
| 01 | Access a protected page without authentication. | Request is denied. |
| 02 | Access an administrative endpoint as a regular user. | Request is denied. |
| 03 | Modify user IDs in request parameters. | Other users' resources remain inaccessible. |
| 04 | Modify role-related parameters. | Unauthorized role changes are rejected. |
| 05 | Modify cookies containing role information. | Server-side authorization remains enforced. |
| 06 | Change HTTP request methods. | Authorization is consistently enforced. |
| 07 | Modify URL paths or use alternative headers. | Access restrictions cannot be bypassed. |
| 08 | Directly access a later step in a multi-step process. | Required authorization checks still apply. |
| 09 | Modify the Referer header. | Authorization does not depend on this client-controlled header. |
| 10 | Access restricted files or resources directly. | Only authorized users can access them. |
| 11 | Attempt unauthorized administrative actions through APIs. | Server rejects the operation. |
| 12 | Test requests with missing or invalid authorization information. | Access is denied securely. |

---

## 🛠️ Security Controls at a Glance

| Security Principle | Recommended Implementation |
|---|---|
| Defense in Depth | Apply multiple complementary security controls. |
| Deny by Default | Reject requests unless explicitly authorized. |
| Least Privilege | Grant only the permissions users require. |
| Centralized Enforcement | Use a consistent application-wide authorization mechanism. |
| Server-Side Validation | Enforce permissions on trusted server-side components. |
| Resource Ownership | Verify that users can access the specific requested objects. |
| Mandatory Authorization | Define permissions for every protected resource. |
| Security Auditing | Review authorization rules and implementation regularly. |
| Security Testing | Test access control across roles, resources, endpoints, and HTTP methods. |
| Logging and Monitoring | Record and investigate suspicious authorization failures. |

---

## 🚀 The Learning Journey

Understanding how to exploit an Access Control vulnerability is only one part of learning web application security.

Understanding how to prevent it is equally important.

The objective of this section is to connect the vulnerabilities explored in the practical labs with the security controls that prevent them.

1. **Understand** — Learn how authentication, authorization, and access control work.
2. **Identify** — Recognize missing or incorrectly implemented authorization checks.
3. **Analyze** — Understand why the vulnerability exists and how it affects the application.
4. **Prevent** — Apply secure authorization design and implementation practices.
5. **Test** — Verify that access restrictions work across different users and requests.
6. **Review** — Continuously audit and improve the application's security controls.

**The ultimate goal is not just to identify broken access control, but to understand how to build applications that prevent it.**

---

## 📚 Trusted References & Further Reading

The following resources were used to develop this prevention guide. They are official documentation and security guidance from PortSwigger and OWASP.

<div align="center">

### 🔬 PortSwigger Web Security Academy

[![PortSwigger](https://img.shields.io/badge/EXPLORE-PortSwigger%20Access%20Control-orange?style=for-the-badge&logo=portswigger)](https://portswigger.net/web-security/access-control)

</div>

| Resource | Description |
|---|---|
| [PortSwigger — Access Control Vulnerabilities](https://portswigger.net/web-security/access-control) | Explains access control, privilege escalation, common vulnerabilities, and prevention principles. |
| [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | Guidance on deny by default, least privilege, and validating permissions on every request. |
| [OWASP — Enforce Access Controls](https://devguide.owasp.org/en/04-design/02-web-app-checklist/07-access-controls/) | Developer checklist for designing and enforcing access controls. |
| [OWASP — Broken Access Control (Top 10)](https://owasp.org/Top10/A01_2025-Broken_Access_Control/) | Overview of Broken Access Control risks and recommended security practices. |
| [OWASP — Implement Access Control](https://top10proactive.owasp.org/the-top-10/c1-accesscontrol/) | Proactive guidance for implementing secure authorization mechanisms. |
| [OWASP — Application Security Verification Standard](https://asvs.owasp.org/) | Security verification requirements for application authorization and access control. |

---

## 🛡️ The Bigger Picture

Access Control is not simply about hiding administrative pages or preventing users from clicking restricted buttons.

It is about ensuring that every request, every resource, and every sensitive operation is protected by correctly implemented authorization rules.

A secure application should never assume that a user is authorized just because they are authenticated or because they followed the expected application workflow.

**Deny by default. Enforce permissions everywhere. Verify every request.**

---

<div align="center">

### 💻 Learn. Prevent. Test. Secure.

**Thanks for visiting!**

Understanding vulnerabilities is important. Knowing how to prevent them is what helps build more secure applications.

![Made for Learning](https://img.shields.io/badge/Made%20For-Cybersecurity%20Learning-blue?style=flat-square)
![Web Security](https://img.shields.io/badge/Domain-Web%20Application%20Security-green?style=flat-square)

</div>

---

### ⚠️ Disclaimer

This repository is maintained for educational and cybersecurity research purposes.

The security recommendations presented here are based on official PortSwigger and OWASP resources.

Always follow secure development practices and test applications only in environments where you have explicit authorization.

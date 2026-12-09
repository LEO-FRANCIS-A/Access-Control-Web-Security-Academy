# Lab 13: Referer-based Access Control

<p align="center">
  <img src="https://img.shields.io/badge/Difficulty-PRACTITIONER-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-SOLVED-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Category-Access%20Control-blue?style=for-the-badge" />
</p>

## Lab Description

This lab demonstrates a broken access control vulnerability where the application relies on the HTTP `Referer` header to determine whether a user is authorized to access administrative functionality.

The `Referer` header is an HTTP request header that indicates the URL of the page from which a request originated. Some applications incorrectly use this header as an authorization mechanism instead of properly validating the authenticated user's permissions on the server side.

Since the `Referer` header can be manipulated by an attacker, relying on it for access control is insecure.

In this lab, the application allows administrators to upgrade and downgrade user roles. However, the application checks the `Referer` header when processing administrative actions instead of properly verifying the user's privileges.

**Objective:** Log in using the credentials `wiener:peter` and exploit the flawed access control mechanism to upgrade the `wiener` account to administrator.

## Exploitation Steps

### 1. Explore the Administrative Functionality

First, I logged in using the provided administrator credentials:

- **Username:** `administrator`
- **Password:** `admin`

After logging in, I navigated to the admin panel and observed the functionality for upgrading and downgrading user roles.

I selected the user `carlos` and initiated the upgrade operation to understand how the application handled administrative requests.

### 2. Intercept the Request Using Burp Suite

I enabled Burp Suite Proxy and intercepted the HTTP request generated when upgrading the user.

After examining the request, I identified the following endpoint:

```http
GET /admin-roles?username=carlos&action=upgrade HTTP/2
```

I also noticed an important HTTP header in the request:

```http
Referer: https://<LAB-ID>.web-security-academy.net/admin
```

This indicated that the application was using the `/admin` page as the Referer when processing the administrative operation.

The request also contained the administrator's session cookie, which authenticated the administrator.

### 3. Identify the Referer-Based Access Control Weakness

After examining the request, I understood that the application was relying on the `Referer` header to determine whether the request originated from the administrative interface.

The important observation was that the application did not properly verify whether the authenticated user actually possessed administrator privileges when processing the role-changing operation.

This created an opportunity to exploit the endpoint using a normal user's authenticated session while supplying the expected Referer header.

### 4. Log In as a Normal User

Next, I logged out of the administrator account and logged in using the normal user credentials:

- **Username:** `wiener`
- **Password:** `peter`

I verified that I was authenticated as `wiener` by navigating to the My Account page.

I also inspected the browser's developer tools and identified the session cookie associated with my account.

![Authenticated as Wiener](./screenshots/Screenshot_09-Dec_16-23-48_9182.png)

### 5. Exploit the Vulnerability

I then used Burp Suite to send the administrative request and modified the parameters and session cookie.

I made the following changes:

1. Changed the `username` parameter to `wiener`.
2. Kept the `action=upgrade` parameter.
3. Preserved the `Referer` header pointing to `/admin`.
4. Replaced the administrator's session cookie with my own authenticated `wiener` session cookie.

The modified request looked like this:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <LAB-ID>.web-security-academy.net
Cookie: session=<WIENER-SESSION>
Referer: https://<LAB-ID>.web-security-academy.net/admin
```

The original administrative request targeted `carlos`:

![Original administrative role-upgrade request](./screenshots/Screenshot_09-Dec_16-22-30_29081.png)

I modified the request to target my own account while retaining the expected Referer header and using my own authenticated session.

![Modified request targeting Wiener](./screenshots/Screenshot_09-Dec_16-25-39_3237.png)

I forwarded the modified request using Burp Suite.

### 6. Verify the Privilege Escalation

The application accepted the request and processed the role upgrade despite the fact that I was authenticated as a normal user.

The server returned:

```http
HTTP/2 302 Found
```

The response also contained:

```http
Location: /admin
```

This indicated that the application redirected the browser back to the administrative page after processing the request.

The lab was successfully solved, demonstrating that I could exploit the Referer-based access control weakness to upgrade my own account to administrator privileges.

**Lab Status: SOLVED**

---

## Vulnerability Analysis

The root cause of this vulnerability is the application's reliance on the HTTP `Referer` header as an authorization mechanism.

The `Referer` header is not a trusted security control because clients can manipulate HTTP request headers.

An attacker can construct a request containing the expected administrative Referer value while authenticating with their own low-privileged session.

If the application does not independently verify the user's permissions on the server side, the attacker can execute administrative operations without authorization.

### Why Is This a Security Issue?

In a real-world application, exploiting this vulnerability could allow an attacker to:

- Escalate privileges from a normal user to an administrator.
- Access restricted administrative functionality.
- Modify user roles and permissions.
- Perform unauthorized administrative operations.

The impact depends on the administrative privileges exposed by the vulnerable application.

## Key Takeaways

1. Never use the HTTP `Referer` header as an authorization mechanism.
2. HTTP headers can be manipulated, so they must not be trusted for security-critical decisions.
3. Every sensitive endpoint must independently verify the authenticated user's permissions.
4. Changing session cookies and request headers in Burp Suite helps identify broken access control vulnerabilities.
5. Always test administrative functionality using a low-privileged account.
6. Successful authentication does not automatically mean that a user is authorized to perform every operation.

## Mitigation

To prevent Referer-based access control vulnerabilities:

1. **Implement server-side authorization:** Verify the authenticated user's permissions before executing sensitive operations.
2. **Never trust HTTP headers:** Do not use `Referer` or other client-controlled headers as proof of authorization.
3. **Enforce role-based access control:** Ensure only users with the appropriate privileges can perform administrative actions.
4. **Validate every request:** Perform authorization checks independently on every sensitive endpoint.
5. **Apply the principle of least privilege:** Grant users only the permissions required for their responsibilities.

## Conclusion

This lab demonstrated how relying on the HTTP `Referer` header for access control can lead to privilege escalation.

By first examining the administrator's role-upgrade request in Burp Suite, I identified that the application expected the Referer header to point to `/admin`.

I then logged in as `wiener`, modified the request to target my own account, retained the expected Referer header, and replaced the administrator's session cookie with my own session cookie.

The application accepted the request and allowed me to upgrade my account to administrator privileges.

The most important lesson is that **HTTP headers such as `Referer` must never be used as a substitute for proper server-side authorization checks.**

---

<p align="center">
  <b>Lab Completed Successfully!</b><br>
  <img src="https://img.shields.io/badge/PortSwigger-Web%20Security%20Academy-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Access%20Control-08-blue?style=flat-square" />
</p>

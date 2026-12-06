# Lab 03: User Role Controlled by Request Parameter

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-orange)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Broken%20Access%20Control-red)

## 1. Lab Overview

This lab demonstrates a **parameter-based access control vulnerability** in which an application determines a user's administrative privileges using a forgeable cookie.

The application contains an administrative panel at `/admin`. However, instead of securely verifying the authenticated user's permissions on the server side, it relies on a client-controlled cookie named `Admin` to determine whether the user has administrative privileges.

By modifying the cookie value from `false` to `true`, an attacker can gain unauthorized access to the administrative panel.

The objective is to log in using the provided credentials, identify and manipulate the vulnerable cookie, access the administrative panel, and delete the user `carlos`.

**Credentials:**

| Field | Value |
|---|---|
| Username | `wiener` |
| Password | `peter` |

## 2. Identifying the Vulnerability

The application uses a cookie named `Admin` to determine whether the current user has administrative privileges.

### Step 1: Log In to the Application

Access the lab and authenticate using the provided credentials:

```text
Username: wiener
Password: peter
```

After successfully logging in, inspect the application's cookies using browser Developer Tools.

Navigate to:

```text
Application → Storage → Cookies
```

### Step 2: Inspect the Cookies

Two important cookies were identified:

| Cookie | Value |
|---|---|
| Admin | false |
| session | Current session identifier |

The `Admin` cookie was particularly interesting because its value directly indicated the user's administrative status.

Initially, the cookie contained:

```http
Admin=false
```

This suggested that the application was using a client-controlled cookie to determine the user's privileges.

### Screenshot: Original Admin Cookie

The screenshot below shows the original cookie configuration, where the `Admin` cookie is set to `false`.

![Original Admin Cookie](screenshots/admin-cookie-false.png)

### Step 3: Analyze the HTTP Request

To understand how the application handled authorization, I inspected the HTTP requests using Burp Suite.

A request to the account page revealed the following:

```http
GET /my-account?id=wiener HTTP/2
Host: <lab-domain>
Cookie: Admin=false; session=<session-value>
```

The important observation was that the `Admin` cookie was included directly in the HTTP request.

Since cookies are transmitted by the browser and can potentially be modified by users, relying on an ordinary client-controlled cookie for authorization decisions creates a security weakness.

### Screenshot: HTTP Request Analysis

The screenshot below shows the captured HTTP request in Burp Suite, including the `Admin=false` cookie.

![Burp Suite Request](screenshots/burp-request.png)

## 3. Exploitation Technique

The vulnerability was exploited through **cookie manipulation**, allowing a normal user to gain unauthorized administrative privileges.

### Step 1: Modify the Admin Cookie

Return to the browser's Developer Tools and navigate to:

```text
Application → Storage → Cookies
```

Locate the `Admin` cookie.

The original value was:

```http
Admin=false
```

Modify it to:

```http
Admin=true
```

Save the change and reload the application.

### Screenshot: Modified Admin Cookie

The screenshot below shows the modified cookie after changing its value to `true`.

![Modified Admin Cookie](screenshots/admin-cookie-true.png)

### Step 2: Access the Administrative Panel

After modifying the cookie, navigate directly to:

```text
/admin
```

The application allowed access to the administrative panel.

This confirmed that the application was trusting the modified cookie when determining whether the user had administrative privileges.

A normal user authenticated as `wiener` had successfully gained access to administrator functionality.

### Screenshot: Administrative Panel

The screenshot below shows the administrative panel accessible after modifying the `Admin` cookie.

The panel displays the registered users, including `wiener` and `carlos`, along with their respective Delete options.

![Administrative Panel](screenshots/admin-panelll.png)

### Step 3: Delete the Target User

Inside the administrative panel, locate the user `carlos`.

Click the corresponding **Delete** link.

The application successfully processed the deletion request, completing the lab objective.

The lab displayed the successful completion notification:

**Congratulations, you solved the lab!**

## 4. Technical Concepts Learned

- **Parameter-Based Access Control:** Using request parameters or cookies to determine user permissions.
- **Cookie Manipulation:** Modifying cookie values to influence application behavior.
- **Vertical Privilege Escalation:** Gaining access to functionality intended for users with higher privileges.
- **Burp Suite HTTP Analysis:** Inspecting HTTP requests and identifying authorization-related cookies.
- **Client-Side Trust Issues:** Understanding why user-controllable values must not be trusted for authorization decisions.
- **Role-Based Access Control (RBAC):** Managing permissions based on user roles.
- **Server-Side Authorization:** Validating user permissions on the backend before allowing privileged operations.

## 5. Root Cause

The primary root cause was the application's reliance on a forgeable client-side cookie for authorization decisions.

The application trusted the value of the `Admin` cookie without independently verifying whether the authenticated user actually possessed administrative privileges.

Because the cookie could be modified by the user, an attacker could change:

```http
Admin=false
```

to:

```http
Admin=true
```

This allowed unauthorized access to administrative functionality.

The application failed to distinguish between a user-provided authorization value and a permission that had been securely established by the server.

## 6. Security Impact

If an application trusts forgeable cookies for authorization, attackers may be able to:

- Gain unauthorized administrative access.
- Access restricted application functionality.
- Delete or modify user accounts.
- Perform privileged administrative operations.
- Access resources intended for higher-privileged users.
- Escalate their privileges without compromising another user's credentials.

The actual impact depends on the administrative functionality exposed by the application.

## 7. Mitigation

1. **Never Trust Client-Controlled Values:** Do not use ordinary cookie values as the sole source of authorization decisions.
2. **Server-Side Role Management:** Store user roles and permissions securely on the server side.
3. **Validate Every Sensitive Request:** Verify the authenticated user's privileges before executing administrative operations.
4. **Implement Role-Based Access Control:** Enforce authorization policies based on trusted user roles.
5. **Secure Session Management:** Associate authenticated sessions with server-validated user identities and permissions.
6. **Apply Least Privilege:** Grant users only the permissions required for their responsibilities.
7. **Protect Authorization Data:** If authorization-related claims are stored in tokens or cookies, protect their integrity using appropriate cryptographic mechanisms and validate them on the server.

Even if cookies are protected against tampering, the server must independently verify that the authenticated user is authorized to perform the requested operation.

## 8. Key Takeaways

- Client-controlled cookies can be manipulated by users.
- Authorization decisions must never rely solely on forgeable cookie values.
- HTTP requests can reveal how applications handle authorization-related parameters.
- Changing a single cookie value can lead to vertical privilege escalation when the server blindly trusts it.
- Authentication and authorization are different security mechanisms.
- The backend must independently validate user permissions before granting access to sensitive functionality.

## 9. Conclusion

This lab demonstrated how an attacker can manipulate a client-side `Admin` cookie to gain unauthorized access to administrative functionality.

By changing the cookie value from `false` to `true`, a normal user authenticated as `wiener` was able to access the administrative panel and delete another user's account.

The key lesson is that **client-controlled parameters must never be blindly trusted for authorization decisions**.

User roles and permissions must be securely managed and validated on the server side. A simple modification to a cookie should never be sufficient to grant administrative privileges.

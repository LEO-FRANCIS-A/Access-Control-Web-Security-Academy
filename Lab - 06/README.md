# Lab 06: Method-Based Access Control Can Be Circumvented

![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-orange)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Broken%20Access%20Control-red)

---

## 1. Lab Objective

The objective of this lab was to exploit a vulnerability in the application's method-based access control mechanism to promote the normal user `wiener` to administrator privileges.

The application implements access controls based partly on HTTP methods. However, the authorization mechanism does not consistently enforce restrictions across different HTTP methods.

By manipulating the HTTP method from `POST` to `GET`, it is possible to bypass the access control restrictions and execute an administrative operation using a normal user's session.

**Provided Credentials:**

| Account | Username | Password |
|---|---|---|
| Administrator | `administrator` | `admin` |
| Normal User | `wiener` | `peter` |

## 2. Understanding the Vulnerability

Method-based access control is an authorization mechanism in which applications enforce permissions based on the HTTP method used to access a resource.

For example, an application might allow:
- `GET` requests to retrieve information.
- `POST` requests to modify application data.
- Administrative operations only through authorized requests.

However, if the application implements authorization checks inconsistently across HTTP methods, an attacker may be able to bypass these restrictions.

In this lab, the application restricts administrative operations when accessed using the original HTTP method (`POST`), but fails to enforce the same restrictions when the operation is requested using `GET`.

This creates an opportunity for **HTTP Method-Based Access Control Bypass**, potentially resulting in vertical privilege escalation.

## 3. Approach and Exploitation

### Step 1: Log In as Administrator

I initially logged into the application using the administrator credentials:

```text
Username: administrator
Password: admin
```

After authentication, I navigated to the administrative panel:

```text
/admin
```

The admin panel provided functionality to upgrade normal users to administrator privileges.

To understand how this functionality worked, I selected the option to upgrade the user `carlos`.

### Step 2: Identify the Administrative Upgrade Request

I opened Burp Suite and intercepted the corresponding HTTP request.

The application generated the following request:

```http
POST /admin-roles HTTP/2
Host: <LAB-ID>.web-security-academy.net
Cookie: session=<ADMIN-SESSION-COOKIE>
Content-Type: application/x-www-form-urlencoded

username=carlos&action=upgrade
```

The server returned:

```http
HTTP/2 302 Found
Location: /admin
```

This indicated that the upgrade operation was successfully processed.

From the request, I identified two important parameters:

- `username`: Specifies the account whose privileges should be modified.
- `action`: Specifies the operation to perform, in this case, `upgrade`.

The administrative endpoint was:

```text
/admin-roles
```

### Step 3: Test the Same Operation Using a Normal User

Next, I attempted to perform the same administrative operation using the normal user account `wiener`.

I modified the username parameter in the intercepted request:

```http
POST /admin-roles HTTP/2

username=wiener&action=upgrade
```

However, the server responded with:

```http
HTTP/2 401 Unauthorized
```

This confirmed that the application was enforcing access restrictions when the administrative operation was requested using the original HTTP method.

At this point, simply changing the username was insufficient to bypass the authorization mechanism.

### Step 4: Investigate HTTP Method Manipulation

I sent the request to Burp Suite Repeater to investigate whether the application enforced authorization consistently across different HTTP methods.

I changed the request method from `POST` to `GET` and moved the parameters from the request body into the URL query string.

The modified request became:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <LAB-ID>.web-security-academy.net
Cookie: session=<SESSION-COOKIE>
```

Initially, the server continued returning:

```http
HTTP/2 401 Unauthorized
```

This was an important troubleshooting step.

After reviewing the request, I discovered that I was still using the administrator's session cookie instead of the session cookie belonging to the normal user.

The HTTP method manipulation alone was not enough. The request also needed to use the correct authenticated user's session.

### Step 5: Obtain the Normal User's Session Cookie

To resolve the issue, I opened a separate incognito browser session and logged into the application using:

```text
Username: wiener
Password: peter
```

I then opened the browser's Developer Tools and navigated to the **Network** tab.

I selected the following request:

```text
/my-account?id=wiener
```

Under the Request Headers section, I located the session cookie associated with the authenticated user.

**Screenshot 01 – Inspecting the Normal User's Session**

![Inspecting the normal user's session cookie](screenshots/01-wiener-session-cookie.png)

I copied the session cookie belonging to `wiener` and returned to Burp Suite Repeater.

I replaced the administrator's session cookie with the normal user's session cookie.

This ensured that the server would process the request as an authenticated normal user.

### Step 6: Verify the Authorization Restriction

Before performing the final exploitation, I tested the modified request again.

The request was:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <LAB-ID>.web-security-academy.net
Cookie: session=<WIENER-SESSION-COOKIE>
```

The server initially returned:

```http
HTTP/2 401 Unauthorized
```

This response demonstrated that the request was still being rejected at this stage.

**Screenshot 02 – Unauthorized Response**

![Unauthorized response during initial testing](screenshots/02-unauthorized-response.png)

This helped identify the need to carefully verify the request configuration, particularly the HTTP method, parameters, and authenticated session.

### Step 7: Successfully Exploit the Vulnerability

After correcting the session cookie and configuring the request properly, I sent the following request through Burp Suite Repeater:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <LAB-ID>.web-security-academy.net
Cookie: session=<WIENER-SESSION-COOKIE>
```

The server responded with:

```http
HTTP/2 302 Found
Location: /admin
```

This time, the application accepted the request.

**Screenshot 03 – Successful GET Request**

![Successful GET request with a 302 response](screenshots/03-successful-get-request.png)

The important observation was that the application allowed the administrative upgrade operation through a `GET` request, even though the corresponding `POST` request was rejected for the normal user.

This confirmed that the authorization restrictions were not consistently enforced across HTTP methods.

### Step 8: Verify the Privilege Escalation

After receiving the successful response, I returned to the browser and refreshed the application.

The application successfully promoted the user `wiener` to administrator privileges.

The successful upgrade request was also consistent with the application's original administrative operation.

**Screenshot 04 – Original Administrative Upgrade Request**

![Original POST administrative upgrade request](screenshots/04-original-admin-upgrade-request.png)

The lab confirmed that the privilege escalation was successful.

**Final Result:**

```text
Congratulations, you solved the lab!
```

The user `wiener` had successfully been promoted to administrator.

## 4. Understanding What Happened Behind the Scenes

The vulnerability existed because the application did not consistently enforce authorization checks across HTTP methods.

The exploitation sequence was:

1. Logged in using the administrator credentials.
2. Identified the administrative upgrade endpoint `/admin-roles`.
3. Captured the original `POST` request used to upgrade users.
4. Attempted the same operation using the normal user account.
5. Received a `401 Unauthorized` response.
6. Investigated whether changing the HTTP method could bypass the restriction.
7. Obtained the correct session cookie belonging to `wiener`.
8. Changed the request method from `POST` to `GET`.
9. Moved the parameters into the URL query string.
10. Successfully executed the upgrade operation.
11. The application promoted `wiener` to administrator privileges.

The critical issue was that the application enforced authorization differently depending on the HTTP method.

## 5. Root Cause

The primary root cause was inconsistent authorization enforcement across HTTP methods.

The application restricted access to the administrative upgrade functionality when the operation was performed using the `POST` method but failed to enforce equivalent authorization checks when the same operation was requested using `GET`.

As a result, an ordinary authenticated user could bypass the intended access control restrictions by modifying the HTTP method.

The application should have enforced the same authorization requirements regardless of the HTTP method used to invoke the administrative functionality.

## 6. Technical Concepts Learned

- **HTTP Method Manipulation:** Changing HTTP methods to investigate and bypass improperly implemented access control mechanisms.
- **Method-Based Access Control:** Understanding how applications enforce authorization restrictions based on HTTP methods.
- **Vertical Privilege Escalation:** Gaining access to functionality intended for users with higher privileges.
- **Burp Suite Repeater:** Modifying and resending HTTP requests to investigate application behavior.
- **Session Cookie Management:** Understanding how session cookies identify authenticated users.
- **HTTP Response Analysis:** Interpreting responses such as `401 Unauthorized` and `302 Found` during security testing.
- **Authorization Testing:** Testing whether authorization controls are consistently enforced across different request methods.

## 7. Security Impact

An attacker who successfully exploits method-based access control vulnerabilities may gain unauthorized access to privileged functionality.

Depending on the application's functionality, this could result in:

- Unauthorized administrative access.
- Privilege escalation from a normal user to an administrator.
- Unauthorized modification of user roles.
- Unauthorized access to restricted resources.
- Execution of administrative operations.
- Compromise of application-level authorization.

## 8. Mitigation

1. **Enforce Server-Side Authorization:** Verify the authenticated user's permissions on every request that accesses sensitive functionality.
2. **Apply Consistent Authorization Checks:** Ensure that all HTTP methods enforce equivalent authorization requirements.
3. **Restrict Administrative Endpoints:** Allow only explicitly authorized users to perform administrative operations.
4. **Validate HTTP Methods:** Use appropriate HTTP methods for application operations and reject unsupported methods.
5. **Implement Role-Based Access Control (RBAC):** Associate permissions with user roles and validate them on the server side.
6. **Apply the Principle of Least Privilege:** Grant users only the permissions required for their responsibilities.
7. **Perform Authorization Testing:** Test all relevant HTTP methods against sensitive endpoints to identify inconsistent access control behavior.

**Important:** Simply restricting an endpoint to a particular HTTP method is not sufficient. Authorization must be independently enforced on the server side for every request.

## 9. Key Takeaway

The most important lesson from this lab is that **access control must be enforced consistently across all HTTP methods.**

An application must never assume that restricting an administrative operation through one HTTP method automatically protects it when accessed through another.

In this lab, the original `POST` request was rejected when submitted using the normal user's session. However, changing the request to `GET`, while using the correct session cookie, allowed the same administrative operation to execute successfully.

This demonstrated how inconsistent method-based authorization can lead to vertical privilege escalation.

**Never rely on HTTP method restrictions alone to protect sensitive functionality. Always enforce proper server-side authorization checks.**

---

**Final Result: SOLVED — Successfully promoted `wiener` to administrator privileges.**

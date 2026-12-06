# Lab 04: User Role Can Be Modified in User Profile

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-orange)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Mass%20Assignment-red)

## 1. Lab Overview

This lab demonstrates a **Mass Assignment vulnerability** that allows an authenticated user to modify sensitive account attributes and escalate their privileges.

The application contains an administrative panel at `/admin`, which is accessible only to authenticated users whose `roleid` is set to `2`.

However, the application's profile-update functionality does not properly restrict which account attributes users are allowed to modify.

By adding an additional `roleid` parameter to the JSON request body of the email-update functionality, an attacker can modify their account role from `1` to `2`.

This results in vertical privilege escalation, allowing a normal user to access administrative functionality.

The objective is to log in using the provided credentials, identify the vulnerable profile-update functionality, manipulate the `roleid` parameter, access the administrative panel, and delete the user `carlos`.

**Credentials:**

| Field | Value |
|---|---|
| Username | `wiener` |
| Password | `peter` |

## 2. Understanding the Vulnerability

Mass Assignment is a vulnerability that occurs when an application automatically assigns user-submitted input parameters to internal object properties without properly restricting which properties can be modified.

Applications commonly provide profile-update functionality that allows users to modify information such as their email address or username.

However, if the backend accepts additional sensitive parameters, such as `roleid`, users might be able to modify attributes that should only be controlled by administrators.

In this lab, the application uses a `roleid` property to determine the user's privileges.

The administrative panel requires:

```json
{
    "roleid": 2
}
```

However, the application initially assigns the normal user a lower-privileged role.

By manipulating the profile-update request, it is possible to change this value and gain administrative privileges.

## 3. Identifying the Vulnerability

### Step 1: Log In to the Application

Access the lab and authenticate using the provided credentials:

```text
Username: wiener
Password: peter
```

After successfully logging in, navigate to the **My account** page.

The application provides functionality to update the user's email address.

### Step 2: Identify the Profile Update Request

Enter a valid email address and click the **Update email** button.

Open Burp Suite and navigate to:

```text
Proxy → HTTP history
```

Locate the request responsible for updating the email address.

The request uses the following endpoint:

```http
POST /my-account/change-email HTTP/2
```

Right-click the request and select **Send to Repeater** to investigate how the application processes profile updates.

### Step 3: Inspect the Original HTTP Response

Before modifying the request, examine the application's response to understand the existing account attributes.

The response contains JSON data similar to:

```json
{
    "username": "wiener",
    "email": "user@example.com",
    "apikey": "...",
    "roleid": 1
}
```

The important observation is:

```json
"roleid": 1
```

This indicates that the account currently has a lower-privileged role.

The lab description specifies that access to the administrative panel requires `roleid` to be `2`.

Therefore, the `roleid` property becomes an important attribute to investigate.

### Screenshot: Original User Role

The screenshot below shows the original server response, where the user's `roleid` is set to `1`.

![Original User Role](screenshots/original-role.png)

## 4. Exploitation Technique

The vulnerability was exploited through **JSON request manipulation**, allowing an ordinary profile-update request to modify a sensitive account attribute.

### Step 1: Inspect the Original JSON Request Body

Inspect the original request in Burp Repeater.

Initially, the request contains the email field:

```json
{
    "email": "user@example.com"
}
```

The application accepts JSON data through this profile-update endpoint.

To test whether additional profile attributes can be modified, add the `roleid` parameter to the request body.

### Step 2: Modify the JSON Request Body

The modified request becomes:

```json
{
    "email": "user@example.com",
    "roleid": 2
}
```

The important modification is:

```json
"roleid": 2
```

This parameter attempts to change the account's role from a normal user to an administrator.

Click **Send** in Burp Repeater.

### Step 3: Analyze the Modified HTTP Response

After sending the modified request, inspect the server's response.

The response contains:

```http
HTTP/2 302 Found
Location: /my-account
Content-Type: application/json
```

The JSON response contains:

```json
{
    "username": "wiener",
    "email": "user@example.com",
    "apikey": "...",
    "roleid": 2
}
```

Compare the original and modified responses:

**Before modification:**

```json
"roleid": 1
```

**After modification:**

```json
"roleid": 2
```

This confirms that the application accepted the additional `roleid` parameter and updated the user's role.

The HTTP `302 Found` response also indicates that the application instructed the browser to redirect to `/my-account`.

### Screenshot: Modified Request and Server Response

The screenshot below shows the modified JSON request containing `roleid: 2` and the corresponding server response confirming the updated role.

![Modified Request and Response](screenshots/modified-request.png)

### Step 4: Access the Administrative Panel

After successfully modifying the role, return to the browser.

Navigate directly to:

```text
/admin
```

The application now grants access to the administrative panel.

This happens because the server recognizes the updated role associated with the authenticated user.

The existing session remains valid, but the user's privileges have changed on the server side.

The administrative panel displays the registered users:

- wiener
- carlos

### Screenshot: Administrative Panel

The screenshot below shows successful access to the administrative panel after modifying the user's role.

![Administrative Panel](screenshots/admin-panellll.png)

### Step 5: Delete the Target User

Locate the user `carlos` in the administrative panel.

Click the corresponding **Delete** link.

The application successfully processes the deletion request, completing the lab objective.

The lab displays the successful completion notification:

**Congratulations, you solved the lab!**

## 5. Understanding What Happened Behind the Scenes

The important part of this exploitation is understanding how modifying the profile-update request changed the user's privileges.

The vulnerable application effectively allowed the user to modify an internal account attribute through a normal profile-update function.

The exploitation sequence was:

1. The user authenticated as `wiener`.
2. The application provided an email-update endpoint.
3. The original response revealed that the account had `roleid: 1`.
4. An additional `roleid` parameter was included in the JSON request body.
5. The application accepted `roleid: 2` and updated the account.
6. The existing session continued identifying the user as `wiener`.
7. When `/admin` was accessed, the server recognized the updated role and granted administrative access.
8. The user `carlos` was successfully deleted.

### Important Observation

We did not need to modify the session cookie or log in again.

The application updated the user's role on the server side, and the existing authenticated session continued to work with the updated privileges.

This demonstrates that authorization decisions were based on the updated account attributes associated with the authenticated user.

## 6. Root Cause

The primary root cause was improper handling of user-submitted profile attributes.

The application allowed users to modify sensitive internal properties, such as `roleid`, through an endpoint intended for updating ordinary profile information.

Instead of restricting updates to explicitly permitted fields, the backend accepted an additional privileged attribute supplied by the client.

This resulted in unauthorized modification of the user's role and successful vertical privilege escalation.

## 7. Technical Concepts Learned

- **Mass Assignment:** Automatically assigning user-submitted parameters to internal application properties without properly restricting modifiable fields.
- **Vertical Privilege Escalation:** Gaining access to functionality intended for users with higher privileges.
- **Parameter Manipulation:** Adding or modifying request parameters to influence application behavior.
- **JSON Request Manipulation:** Modifying JSON request bodies to test how the backend processes additional attributes.
- **Burp Suite Repeater:** Intercepting, modifying, and resending HTTP requests to investigate application behavior.
- **HTTP Response Analysis:** Comparing server responses to identify changes in account attributes.
- **Role-Based Access Control (RBAC):** Managing permissions based on user roles.
- **Server-Side Authorization:** Validating user permissions on the backend before allowing privileged operations.

## 8. Security Impact

Successful exploitation of this vulnerability can allow ordinary users to modify their privileges and gain unauthorized administrative access.

Depending on the functionality exposed by the application, this could result in:

- Unauthorized administrative access.
- Modification of user roles and permissions.
- Unauthorized deletion of user accounts.
- Modification of sensitive application data.
- Access to restricted administrative functionality.
- Complete compromise of application-level authorization.

## 9. Mitigation

1. **Implement Allowlisted Fields:** Explicitly define which account attributes users are permitted to modify.
2. **Protect Sensitive Attributes:** Never allow ordinary profile-update functionality to modify properties such as `roleid`, `isAdmin`, or account permissions.
3. **Server-Side Role Management:** Store authorization-related attributes securely on the server side.
4. **Validate User Permissions:** Verify authorization before processing sensitive operations.
5. **Implement Proper RBAC:** Enforce access restrictions based on trusted user roles.
6. **Apply Least Privilege:** Grant users only the permissions required for their responsibilities.
7. **Avoid Unrestricted Mass Assignment:** Do not automatically bind unrestricted user input to internal application objects.

For example, instead of accepting every property submitted by the client, the backend should explicitly extract permitted fields such as the email address and ignore or reject unauthorized attributes.

## 10. Key Takeaways

- Mass Assignment can expose sensitive internal application attributes.
- Profile-update functionality should only accept explicitly permitted fields.
- JSON request bodies can be manipulated to test backend parameter handling.
- A vulnerable profile-update endpoint can lead to vertical privilege escalation.
- Sensitive authorization attributes must never be controlled by ordinary users.
- Server-side validation is essential for protecting user roles and permissions.

## 11. Conclusion

This lab demonstrated how an attacker can exploit a Mass Assignment vulnerability to modify their account privileges through a normal profile-update function.

By adding a `roleid` parameter to the JSON request body, we were able to change the account's role from `1` to `2` and gain access to the administrative panel.

The key lesson is that **profile-update functionality must never expose sensitive internal attributes to unauthorized modification**.

Applications must explicitly control which properties users can modify and enforce authorization rules on the server side.

A seemingly harmless email-update endpoint can become a privilege escalation vulnerability when the backend blindly accepts additional user-submitted attributes.

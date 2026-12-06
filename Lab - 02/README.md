# Lab 02: Unprotected Admin Functionality with Unpredictable URL

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-orange)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Broken%20Access%20Control-red)

## 1. Lab Overview

This lab demonstrates an **Unprotected Admin Functionality vulnerability involving an unpredictable URL**.

The application contains an administrative panel located at a non-obvious URL. Although the URL is difficult to guess, it is disclosed within the application's client-side JavaScript code.

By inspecting the webpage's source code, an attacker can discover the hidden administrative endpoint and access it directly without administrator privileges.

The objective is to identify the unpredictable administrative URL, access the admin panel, and use its functionality to delete the user `carlos`.

Unlike the previous lab, where the administrative endpoint was disclosed through `robots.txt`, this lab demonstrates how sensitive endpoints can be exposed through client-side JavaScript.

## 2. Identifying the Vulnerability

The application dynamically generates the administrative panel link using JavaScript.

However, the administrative URL is included in the JavaScript delivered to every user, regardless of their privileges.

### Step 1: Inspect the Application

After accessing the lab, I explored the application and observed that no administrative panel link was displayed in the normal user interface.

This initially suggested that administrative functionality was restricted to privileged users.

However, hiding the administrative link does not necessarily mean that the corresponding endpoint is protected.

### Step 2: Inspect the Page Source

I inspected the webpage's HTML and embedded JavaScript to identify potentially exposed administrative information.

The following JavaScript code was particularly important:

```javascript
var isAdmin = false;

if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];

    var adminPanelTag = document.createElement("a");

    adminPanelTag.setAttribute("href", "/admin-capxqd");

    adminPanelTag.innerText = "Admin panel";

    topLinksTag.append(adminPanelTag);
}
```

The important observations were:

- The variable `isAdmin` is set to `false`.
- The administrative link is created only when `isAdmin` evaluates to `true`.
- The administrative endpoint `/admin-capxqd` is still present in the client-side JavaScript.
- The URL is therefore accessible to anyone who inspects the webpage's source code.

Although the administrative link is hidden from normal users, the actual endpoint is exposed.

### Screenshot: JavaScript Source Code

The screenshot below shows the embedded JavaScript containing the hidden administrative URL.

![JavaScript Source](screenshots/javascript-source.png)

### Important Observation

The application uses a client-side condition to control the visibility of the administrative link.

However, this condition does not enforce authorization on the server.

The variable `isAdmin` only determines whether the link is displayed in the browser. It does not prevent users from manually accessing the administrative endpoint.

## 3. Exploitation Technique

The vulnerability was exploited using **client-side code inspection followed by forced browsing**.

### Step 1: Identify the Hidden Administrative URL

While inspecting the JavaScript source, I discovered the following endpoint:

```text
/admin-capxqd
```

This was the unpredictable administrative URL exposed by the application.

### Step 2: Access the Administrative Panel

After identifying the endpoint, I navigated directly to:

```text
https://<LAB-ID>.web-security-academy.net/admin-capxqd
```

The application allowed access to the administrative panel without verifying whether the current user had administrator privileges.

This demonstrated the absence of proper server-side authorization checks.

### Step 3: Identify the Administrative Functionality

After accessing the administrative panel, a user management interface was displayed.

The panel contained the following registered users:

- wiener
- carlos

Each user had an associated Delete option.

This confirmed that the administrative interface exposed privileged user-management functionality.

### Screenshot: Unprotected Administrative Panel

The screenshot below shows the administrative panel accessed through the discovered unpredictable URL.

![Admin Panel](screenshots/admin-panell.png)

### Step 4: Delete the Target User

I located the user `carlos` in the administrative user list and clicked the corresponding **Delete** option.

The application successfully processed the deletion request.

The page displayed the confirmation message:

```text
User deleted successfully!
```

The lab was successfully completed.

### Screenshot: Lab Solved

The screenshot below confirms the successful deletion of the user `carlos` and completion of the lab.

![Lab Solved](screenshots/lab-solvedd.png)

## 4. Technical Concepts Learned

- **Broken Access Control:** Failure to properly enforce authorization restrictions on sensitive functionality.
- **Security Through Obscurity:** Relying on hidden or difficult-to-guess URLs instead of implementing actual security controls.
- **Client-Side Code Inspection:** Examining HTML and JavaScript to discover sensitive information exposed by an application.
- **Unpredictable URLs:** Non-obvious application endpoints that may still be discovered through client-side resources.
- **Forced Browsing:** Directly navigating to discovered endpoints that are not accessible through the normal user interface.
- **Vertical Privilege Escalation:** Gaining access to functionality intended for users with higher privileges.
- **Server-Side Authorization:** Validating user permissions on the backend before allowing access to sensitive functionality.

## 5. Root Cause

The primary root cause is the application's reliance on **security through obscurity**.

Although the administrative URL is unpredictable, it is exposed within client-side JavaScript that is delivered to normal users.

Additionally, the application fails to implement proper server-side authorization checks when users access the administrative endpoint.

The developer incorrectly assumes that hiding the administrative link and using an unpredictable URL are sufficient security measures.

However, client-side restrictions only control what users see. They cannot enforce access restrictions on the server.

## 6. Security Impact

An attacker who discovers an unprotected administrative URL may gain access to privileged application functionality.

Depending on the administrative operations exposed, successful exploitation could result in:

- Unauthorized access to administrative interfaces.
- Unauthorized deletion or modification of user accounts.
- Manipulation of application data.
- Unauthorized execution of privileged operations.
- Vertical privilege escalation.
- Further compromise of application functionality.

The actual impact depends on the administrative operations available to the attacker.

## 7. Mitigation

1. **Implement Server-Side Authorization:** Verify the user's permissions before allowing access to administrative endpoints.
2. **Never Rely on Unpredictable URLs:** Difficult-to-guess URLs must not be treated as a security mechanism.
3. **Avoid Exposing Sensitive Information:** Do not unnecessarily disclose administrative endpoint details through client-side JavaScript.
4. **Validate User Permissions:** Check the authenticated user's roles and privileges for every sensitive request.
5. **Apply Least Privilege:** Grant users only the permissions required for their responsibilities.
6. **Implement Deny-by-Default Policies:** Restrict access to protected functionality unless explicitly authorized.

Even if an attacker successfully discovers an administrative URL, the backend must independently verify whether the requesting user has permission to access it.

## 8. Key Takeaways

- An unpredictable URL does not provide actual access control.
- Client-side JavaScript can expose sensitive application endpoints.
- Hiding an administrative link does not prevent direct URL access.
- Forced browsing can be used to access hidden application functionality.
- Client-side restrictions must never replace server-side authorization.
- Every sensitive endpoint must independently validate user permissions.

## 9. Conclusion

This lab demonstrated how an attacker can discover an unpredictable administrative URL by inspecting client-side JavaScript and subsequently access the administrative panel through direct URL navigation.

Despite the administrative link being hidden from normal users, the endpoint remained accessible because the application did not enforce proper server-side authorization.

The key lesson is that **security through obscurity is not a substitute for proper access control**.

Regardless of whether an administrative URL is predictable or unpredictable, the application must enforce authorization checks on the server before granting access to privileged functionality.

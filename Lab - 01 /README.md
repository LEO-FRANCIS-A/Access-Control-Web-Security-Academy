# Lab 01: Unprotected Admin Functionality

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-orange)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Broken%20Access%20Control-red)

## 1. Lab Overview

This lab demonstrates an **Unprotected Admin Functionality** vulnerability that allows an unauthorized user to access administrative features without proper authorization checks.

The application exposes an administrative panel through a publicly accessible endpoint. Although this functionality is not directly visible to normal users, its location can be discovered through the application's `robots.txt` file.

By accessing the administrative panel directly, a normal user can perform privileged operations, including deleting other user accounts.

The objective is to discover the administrative functionality and delete the user `carlos` without having administrator privileges.

## 2. Identifying the Vulnerability

The application does not properly restrict access to its administrative functionality.

Instead of implementing server-side authorization checks, it relies on keeping the administrative endpoint hidden from normal users.

### Step 1: Inspect robots.txt

The first step was to inspect the application's publicly accessible `robots.txt` file.

The file contained the following entry:

```text
User-agent: *
Disallow: /administrator-panel
```

This revealed the location of the administrative panel.

Although `robots.txt` is intended to provide crawling instructions to search engines, it can unintentionally disclose sensitive application endpoints.

### Screenshot: robots.txt Discovery

The screenshot below shows the administrative endpoint disclosed through the `robots.txt` file.

![robots.txt Discovery](screenshots/robots-txt.png)

### Step 2: Access the Administrative Panel

After discovering the endpoint, I navigated directly to:

```text
/administrator-panel
```

The application allowed access to the administrative panel without verifying whether the current user had administrator privileges.

The panel displayed a list of registered users along with an option to delete their accounts.

### Screenshot: Unprotected Admin Panel

The screenshot below shows the administrative functionality accessible without proper authorization.

![Unprotected Admin Panel](screenshots/admin-panel.png)

## 3. Exploitation Technique

The vulnerability was exploited through **forced browsing**, which involves directly accessing application resources that are not linked or visible through the normal user interface.

### Exploitation Steps

1. Inspected the application's `robots.txt` file.
2. Identified the hidden administrative endpoint `/administrator-panel`.
3. Accessed the endpoint directly using the browser.
4. Observed that the application allowed access without administrator privileges.
5. Located the user `carlos` in the administrative user list.
6. Selected the delete option associated with `carlos`.
7. Successfully deleted the account and completed the lab.

### Screenshot: Lab Solved

The screenshot below confirms that the user `carlos` was successfully deleted.

![Lab Solved](screenshots/lab-solved.png)

## 4. Technical Concepts Learned

- **Broken Access Control:** Failure to properly enforce authorization restrictions.
- **Unprotected Functionality:** Sensitive application features accessible without appropriate permission checks.
- **Vertical Privilege Escalation:** Gaining access to functionality intended for users with higher privileges.
- **Forced Browsing:** Directly accessing hidden or unlinked application endpoints.
- **robots.txt Discovery:** Identifying potentially sensitive paths through publicly accessible crawler instructions.
- **Server-Side Authorization:** Enforcing permission checks on the server before allowing access to protected functionality.

## 5. Root Cause

The primary root cause is the absence of proper server-side authorization checks on the administrative endpoint.

The application assumes that hiding the administrative URL from normal users is sufficient to protect privileged functionality.

However, users can manually discover and access these endpoints through direct URL navigation.

The application fails to verify whether the requesting user has the necessary administrative privileges before allowing access to sensitive operations.

## 6. Security Impact

Successful exploitation can allow unauthorized users to access administrative functionality and perform privileged operations.

Potential impacts include:

- Unauthorized access to administrative panels.
- Deletion or modification of user accounts.
- Unauthorized manipulation of application data.
- Privilege escalation.
- Compromise of sensitive application functionality.

The actual impact depends on the administrative operations exposed by the application.

## 7. Security Takeaways

- Never rely on hidden URLs to protect sensitive functionality.
- Implement server-side authorization checks for every privileged endpoint.
- Verify user roles and permissions before executing administrative operations.
- Do not treat `robots.txt` as a security mechanism.
- Apply the principle of least privilege.
- Use deny-by-default access control policies.
- Test administrative functionality using low-privileged accounts.

## 8. Conclusion

This lab demonstrated how an attacker can discover hidden administrative functionality through `robots.txt` and access it directly without administrator privileges.

The vulnerability allowed a normal user to access the administrative panel and delete another user's account.

The key lesson is that **hiding functionality does not mean protecting functionality**.

Every sensitive endpoint must enforce proper server-side authorization checks to ensure that only users with the appropriate privileges can access or execute administrative operations.

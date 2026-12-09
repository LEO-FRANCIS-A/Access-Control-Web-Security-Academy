# Lab 07: User ID Controlled by Request Parameter

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=for-the-badge)
![Vulnerability](https://img.shields.io/badge/Type-Horizontal%20Privilege%20Escalation-red?style=for-the-badge)

## Objective

The objective of this lab was to exploit a horizontal privilege escalation vulnerability in the user account page to obtain the API key belonging to another user, `carlos`, and submit it as the solution.

## Understanding the Vulnerability

Horizontal privilege escalation occurs when an authenticated user can access another user's resources or information at the same privilege level by manipulating an identifier.

In this lab, the application uses a URL parameter called `id` to identify which user's account information should be displayed.

The vulnerability exists because the application does not properly verify whether the currently authenticated user is authorized to access the account specified by the `id` parameter.

## Steps to Exploit

### 1. Log in to the Application

I started by logging in to the Web Security Academy application using the provided credentials:

- **Username:** `wiener`
- **Password:** `peter`

After successfully logging in, I navigated to the **My Account** page.

### 2. Inspect the Account URL

While viewing my account page, I observed that the URL contained the following parameter:

```http
/my-account?id=wiener
```

The `id` parameter determines which user's account information is retrieved by the application.

I identified this parameter as a potential attack surface because it directly controls the user account being accessed.

**Screenshot – Original User Account**

![Wiener's Account](screenshots/Screenshot_09-Dec_12-16-10_4551.png)

### 3. Manipulate the User ID

To test whether the application properly enforced access controls, I modified the URL by replacing `wiener` with `carlos`.

**Original URL:**

```http
/my-account?id=wiener
```

**Modified URL:**

```http
/my-account?id=carlos
```

I then loaded the modified URL in the browser.

### 4. Access Carlos's Account Information

The application did not properly validate whether I had permission to access Carlos's account.

Instead of restricting access, it returned Carlos's account page.

I was able to view the following information:

- **Username:** `carlos`
- **API Key:** The API key belonging to Carlos.

This confirmed that the application was vulnerable to horizontal privilege escalation through insecure direct object reference (IDOR).

**Screenshot – Accessing Carlos's Account**

![Carlos's Account Information](screenshots/Screenshot_09-Dec_12-17-30_30770.png)

### 5. Retrieve and Submit the API Key

After accessing Carlos's account page, I copied his API key.

I then returned to the lab interface, selected **Submit solution**, and submitted the retrieved API key.

The application displayed a prompt asking for the answer. After entering the API key and confirming, the lab accepted the submitted solution.

**Screenshot – Submitting Carlos's API Key**

![API Key Submission](screenshots/Screenshot_09-Dec_12-18-10_21352.png)

The application successfully validated the API key, and the lab was marked as solved.

## Technical Explanation

The vulnerability occurred because the application trusted the user-controlled `id` parameter to determine which account information should be displayed.

Although I was authenticated as `wiener`, I could simply change the parameter to `carlos` and retrieve another user's sensitive information.

The application failed to implement proper server-side authorization checks to ensure that the authenticated user was only allowed to access their own account.

This is an example of **Broken Access Control**, specifically **Horizontal Privilege Escalation**.

## Key Takeaways

1. Never trust user-controlled parameters such as `id`, `username`, or `account_id` for authorization decisions.
2. Authentication and authorization are different. Being logged in does not automatically grant permission to access another user's resources.
3. Applications must perform server-side authorization checks for every request involving user-specific resources.
4. Changing identifiers in URLs, query parameters, or request bodies is a useful way to test for IDOR vulnerabilities.
5. Sensitive information such as API keys, personal details, and account information must only be accessible to authorized users.

## Conclusion

I successfully exploited a horizontal privilege escalation vulnerability by manipulating the `id` query parameter in the account page URL.

By changing `id=wiener` to `id=carlos`, I accessed Carlos's account information and retrieved his API key without having his login credentials or authorization.

This lab demonstrated how improper server-side access control can allow authenticated users to access sensitive information belonging to other users simply by modifying a request parameter.

**Final Result: LAB SOLVED ✅**

---

**Vulnerability:** Broken Access Control – Horizontal Privilege Escalation (IDOR)

**Difficulty:** Apprentice

**Status:** Solved

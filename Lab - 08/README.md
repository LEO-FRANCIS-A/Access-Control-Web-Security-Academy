# Lab 08: User ID Controlled by Request Parameter, with Unpredictable User IDs

![Difficulty](https://img.shields.io/badge/Difficulty-APPRENTICE-green?style=for-the-badge)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Horizontal%20Privilege%20Escalation-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-SOLVED-brightgreen?style=for-the-badge)

## Objective

The objective of this lab was to exploit a horizontal privilege escalation vulnerability to obtain the API key belonging to another user, `carlos`.

Unlike the previous lab, where users were identified using predictable usernames, this application uses **Globally Unique Identifiers (GUIDs)** to identify individual users.

Therefore, simply changing the username in the URL would not work. I needed to discover Carlos's GUID before accessing his account.

## Methodology

### 1. Log in to the Application

I started by logging into the application using the credentials provided:

- **Username:** `wiener`
- **Password:** `peter`

After successfully logging in, I navigated to the **My Account** page and observed that the application displayed my username and API key.

I also inspected the account URL and noticed that the application used a GUID as the value of the `id` parameter instead of a username.

**Screenshot:**

![Wiener's Account Page](screenshots/Screenshot_09-Dec_12-59-02_16727.png)

### 2. Identify the Vulnerable Parameter

The account page URL followed this structure:

```http
/my-account?id=<GUID>
```

This indicated that the application relied on the `id` parameter to determine which user's account information should be displayed.

I suspected that changing this parameter might allow me to access another user's account. However, I first needed to obtain the GUID associated with Carlos.

### 3. Discover Carlos's GUID Through the Blog

Since the GUID was unpredictable, guessing it was not a practical approach.

I explored the application's blog section and found a blog post published by `carlos`.

I inspected the page source using the browser's Developer Tools and examined the HTML associated with the blog author's name.

I discovered that Carlos's name was linked to a URL containing his unique GUID:

```http
/blogs?userId=39a05c52-b005-4d24-9b3d-d5f0048173cf
```

This revealed an important piece of information: although the application used unpredictable GUIDs, it exposed those identifiers elsewhere in the application.

I copied Carlos's GUID from the blog author's hyperlink.

**Screenshot:**

![Discovering Carlos's GUID in the Blog HTML](screenshots/Screenshot_09-Dec_13-00-29_7389.png)

### 4. Access Carlos's Account

After obtaining the GUID, I returned to the account page and modified the `id` parameter in the URL.

I replaced my own GUID with Carlos's GUID:

```http
/my-account?id=39a05c52-b005-4d24-9b3d-d5f0048173cf
```

I loaded the modified URL and observed that the application displayed Carlos's account information instead of Wiener's.

This confirmed that the application was vulnerable to horizontal privilege escalation.

**Screenshot:**

![Successfully Accessing Carlos's Account](screenshots/Screenshot_09-Dec_13-01-30_23549.png)

### 5. Extract Carlos's API Key

After successfully accessing Carlos's account page, I observed that the application displayed his username and API key.

I copied Carlos's API key:

```text
GGpWIVpN68l7zMCKe6FYfmGHvRUJnCSU
```

I then entered the extracted API key into the lab's solution prompt.

The application accepted the API key, and the lab was successfully marked as solved.

**Screenshot:**

![Submitting Carlos's API Key](screenshots/Screenshot_09-Dec_13-02-05_18432.png)

## Vulnerability Analysis

The root cause of this vulnerability was **Broken Access Control**.

Although the application used unpredictable GUIDs to identify users, it failed to enforce proper server-side authorization checks when processing requests to the account page.

The application trusted the user-supplied `id` parameter without verifying whether the authenticated user was authorized to access the requested account.

The GUID was not intended to be a security mechanism. Even though it was difficult to guess, it was exposed through another feature of the application, specifically the blog author's hyperlink.

This demonstrates that unpredictable identifiers alone cannot prevent horizontal privilege escalation.

## Key Takeaways

1. **Horizontal Privilege Escalation:** Changing a user identifier to access another user's account can expose sensitive information.
2. **GUID Enumeration:** Unpredictable identifiers are harder to guess, but they can still be discovered through other application features.
3. **Information Disclosure:** Blog posts, comments, reviews, and other publicly accessible content may expose identifiers associated with different users.
4. **IDOR (Insecure Direct Object Reference):** The application failed to verify whether the authenticated user had permission to access the requested account.
5. **Server-Side Authorization:** Every request involving user-specific resources must include proper authorization checks. Authentication alone is not sufficient.

## Conclusion

In this lab, I demonstrated how an application can be vulnerable to horizontal privilege escalation even when it uses unpredictable GUIDs to identify users.

Instead of attempting to guess Carlos's GUID, I explored the blog functionality and inspected the HTML source of a blog post published by Carlos. I discovered that his GUID was exposed in the hyperlink associated with his username.

Using that GUID, I modified the `id` parameter in the account page URL and successfully accessed Carlos's account, where I extracted his API key.

The main lesson from this lab is that **unpredictable identifiers do not provide access control. Proper server-side authorization must be implemented to ensure that users can only access resources they are authorized to view.**

---

**Final Result: LAB SOLVED ✅**

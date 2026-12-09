# Lab 09: User ID Controlled by Request Parameter with Data Leakage in Redirect

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-orange?style=for-the-badge)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Broken%20Access%20Control-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=for-the-badge)

## Objective

This lab contains a horizontal privilege escalation vulnerability in the user account functionality. The application uses a request parameter (`id`) to identify which user's account information should be displayed. However, it does not properly enforce access control when users attempt to access another user's account.

Additionally, the application contains a data leakage vulnerability where sensitive information is included in the response body of an HTTP redirect.

The objective was to obtain the API key belonging to the user `carlos` and submit it as the lab solution.

## Methodology

### 1. Logging into the Application

I started by logging into the application using the provided credentials:

- **Username:** `wiener`
- **Password:** `peter`

After successfully logging in, I navigated to the My Account page.

The account page displayed my username (`wiener`) along with my personal API key.

**Screenshot:**

![Wiener's Account Page](screenshots/Screenshot_09-Dec_13-12-31_20043.png)

### 2. Identifying the Vulnerable Parameter

I inspected the account page URL and noticed that the application used the following request parameter to identify the user:

```http
GET /my-account?id=wiener HTTP/2
```

The `id` parameter appeared to control which user's account information was retrieved.

Based on this observation, I suspected that changing the parameter value might allow me to access another user's account.

### 3. Attempting Horizontal Privilege Escalation

I modified the URL by replacing `wiener` with `carlos`:

```http
GET /my-account?id=carlos HTTP/2
```

I sent the modified request while maintaining my existing authenticated session as `wiener`.

The application responded with:

```http
HTTP/2 302 Found
Location: /login
```

At first, it appeared that the application had prevented access to Carlos's account because it redirected me to the login page.

However, instead of stopping there, I decided to inspect the complete HTTP response in Burp Suite.

### 4. Discovering the Data Leakage in the Redirect Response

While examining the response in Burp Suite, I noticed something interesting.

Although the server returned a `302 Found` status code and instructed the browser to redirect to `/login`, the response also contained an HTML body.

**Screenshot:**

![302 Redirect Response in Burp Suite](screenshots/Screenshot_09-Dec_13-12-42_4045.png)

This was the critical vulnerability in the lab.

The application attempted to prevent unauthorized access by redirecting the user to the login page. However, it had already included sensitive account information in the response body.

Since Burp Suite allows us to inspect the complete HTTP response, I could retrieve information that was not visibly displayed in the browser.

### 5. Extracting Carlos's API Key

I examined the HTML content in the Burp Suite response and located the account information.

The response contained the following HTML structure:

```html
<div id="account-content">
    <p>Your username is: carlos</p>
    <div>
        Your API Key is: [Carlos's API Key]
    </div>
</div>
```

**Screenshot:**

![Extracting Carlos's API Key from the Redirect Response](screenshots/Screenshot_09-Dec_13-12-56_24281.png)

Even though the response instructed the browser to navigate to `/login`, the sensitive information was already present in the original response body.

I copied the API key belonging to Carlos.

### 6. Submitting the Solution

Finally, I returned to the PortSwigger lab page, clicked **Submit solution**, and entered the extracted API key.

**Screenshot:**

![Submitting Carlos's API Key](screenshots/Screenshot_09-Dec_13-13-18_17115.png)

The application accepted the API key, and the lab was successfully marked as **Solved**.

## Vulnerability Analysis

This lab demonstrates two related security weaknesses.

### 1. Horizontal Privilege Escalation

The application relies on the user-controlled `id` parameter to retrieve account information.

By modifying this parameter from `wiener` to `carlos`, I could request another user's account data.

### 2. Sensitive Information Disclosure in Redirect Responses

Even though the application returned a `302 Found` response and redirected the browser to the login page, it failed to remove sensitive information from the response body.

The redirect did not prevent the disclosure because the API key was already present in the HTTP response sent to the client.

This demonstrates that a redirect response does not automatically guarantee that unauthorized users cannot access sensitive information.

## Key Takeaways

1. **User-Controlled Parameters:** Never trust parameters such as `id` when accessing sensitive resources without proper authorization checks.
2. **Server-Side Authorization:** Always implement server-side authorization checks for every account-specific request.
3. **HTTP Redirects:** Returning a redirect response does not automatically prevent information disclosure.
4. **Sensitive Information Disclosure:** Sensitive information must never be included in unauthorized HTTP response bodies, even when the response status is `302 Found`.
5. **Burp Suite:** Burp Suite Repeater is useful for inspecting complete HTTP responses, including response bodies that browsers might not display after following redirects.
6. **Response Inspection:** Always inspect the complete HTTP response rather than relying only on the HTTP status code.

## Conclusion

This lab demonstrated how an application can appear to enforce access control through HTTP redirects while still leaking sensitive information in the redirect response body.

By modifying the `id` parameter and inspecting the complete HTTP response in Burp Suite, I successfully retrieved Carlos's API key and solved the lab.

The most important lesson from this lab is that **redirecting an unauthorized user is not a substitute for proper server-side authorization. Sensitive information must never be returned to users who are not authorized to access it.**

---

**Final Result: LAB SOLVED ✅**

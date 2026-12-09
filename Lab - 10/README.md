# Lab 10: User ID Controlled by Request Parameter with Password Disclosure

<p align="center">
  <img src="https://img.shields.io/badge/DIFFICULTY-APPRENTICE-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VULNERABILITY-ACCESS%20CONTROL-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-SOLVED-brightgreen?style=for-the-badge" />
</p>

---

## 📌 Lab Overview

This lab demonstrates a **horizontal privilege escalation vulnerability** caused by insecure access control. The application uses a user-controlled request parameter (`id`) to retrieve account information without properly verifying whether the authenticated user is authorized to access the requested account.

Additionally, the application exposes users' existing passwords through the HTML response. Although the password is displayed as masked characters in the browser, its actual value is included in the HTML source.

By exploiting these weaknesses, it is possible to retrieve the administrator's password, gain administrative access, and delete another user.

### 🎯 Objective

Retrieve the administrator's password and use it to log in to the administrator account. Then, access the Admin Panel and delete the user `carlos`.

### 🔑 Provided Credentials

| Username | Password |
|---|---|
| `wiener` | `peter` |

---

## 🛠️ Methodology

### 1. Logging into the Application

I started by accessing the lab and logging in using the provided credentials:

```text
Username: wiener
Password: peter
```

After successfully authenticating, I navigated to the **My Account** page.

I opened Burp Suite and intercepted the request generated when accessing the account page.

The request looked like:

```http
GET /my-account?id=wiener HTTP/2
```

I sent this request to Burp Repeater for further investigation.

### 2. Inspecting the Account Response

While examining the HTTP response, I noticed that the application included the user's account information directly in the HTML response.

More importantly, the password field contained an existing password in its `value` attribute.

```html
<input required type="password"
       name="password"
       value="..."/>
```

Although the password appeared as masked characters in the browser, the actual password was present in the HTML response.

This revealed a potential sensitive information disclosure vulnerability.

**Screenshot – Inspecting Wiener's Account Response**

![Wiener Account Response]()
screenshots/Screenshot_09-Dec_14-03-29_13434.png

### 3. Identifying the Vulnerable User ID Parameter

I identified that the application used the `id` parameter to determine which user's account information should be displayed.

```http
GET /my-account?id=wiener HTTP/2
```

Since the application relied on a user-controlled parameter, I decided to test whether changing its value would allow access to other users' accounts.

I modified the parameter to:

```http
GET /my-account?id=carlos HTTP/2
```

The application returned Carlos's account information, confirming that the parameter could be manipulated to access another user's account.

I then changed the parameter to:

```http
GET /my-account?id=administrator HTTP/2
```

This allowed me to retrieve the administrator's account page.

### 4. Retrieving the Administrator's Password

After modifying the request to target the administrator account, I examined the complete HTTP response in Burp Repeater.

The response contained the administrator's account information, including the password field.

```html
<input required type="password"
       name="password"
       value="ADMINISTRATOR_PASSWORD"/>
```

The browser masked the password visually, but the actual value was exposed in the HTML response.

This meant that I could retrieve the administrator's password without knowing it beforehand.

**Screenshot – Administrator Account Page**

![Administrator Account](screenshots/Screenshot_09-Dec_14-02-36_22829.png)

**Screenshot – Extracting Administrator Password Through Burp Repeater**

![Administrator Password Disclosure](screenshots/Screenshot_09-Dec_14-01-35_13311.png)


### 5. Accessing the Administrator Account

After retrieving the administrator's password, I returned to the login page and authenticated using the extracted credentials.

```text
Username: administrator
Password: [Retrieved administrator password]
```

After successful authentication, I gained access to the administrator account.

### 6. Accessing the Admin Panel

Once authenticated as the administrator, I navigated to the **Admin Panel**.

The panel displayed the registered users, including:

- `wiener`
- `carlos`

The presence of the administrative functionality confirmed that I had successfully gained administrator-level access.

**Screenshot – Admin Panel and Registered Users**

![Admin Panel](screenshots/Screenshot_09-Dec_14-02-49_6995.png)

### 7. Verifying Account Access and Deleting Carlos

I also examined the account response for Carlos using Burp Repeater.

The response confirmed that the application was returning account-specific information based on the modified `id` parameter.

**Screenshot – Accessing Carlos's Account Information**

![Carlos Account Response](screenshots/Screenshot_09-Dec_14-00-21_4688.png)


Finally, I returned to the Admin Panel and clicked the **Delete** option associated with the `carlos` account.

The application successfully deleted the user.

The lab displayed the confirmation:

**Congratulations, you solved the lab!**

**Screenshot – Successful Lab Completion**

![Lab Solved](screenshots/Screenshot_09-Dec_14-03-10_17607.png)

---

## 🔍 Vulnerability Analysis

This lab demonstrates two important security weaknesses.

### 1. Broken Access Control (IDOR)

The application uses a user-controlled `id` parameter to identify which account should be retrieved.

However, it does not properly validate whether the authenticated user has permission to access the requested account.

By modifying:

```http
GET /my-account?id=wiener
```

To:

```http
GET /my-account?id=administrator
```

An attacker can access another user's account information.

This is an example of **Insecure Direct Object Reference (IDOR)** resulting in horizontal privilege escalation.

### 2. Sensitive Information Disclosure

The application exposes the existing password through an HTML password input field.

```html
<input type="password" value="..."/>
```

The `type="password"` attribute only masks the displayed characters in the browser.

It does not encrypt or protect the underlying value.

Anyone who can inspect the HTTP response can retrieve the actual password.

Combining this weakness with the IDOR vulnerability allows an attacker to obtain administrator credentials and compromise the administrative account.

---

## ⚠️ Security Impact

An attacker exploiting these vulnerabilities could potentially:

- Access other users' account information.
- Retrieve sensitive credentials from HTTP responses.
- Compromise administrator accounts.
- Escalate privileges from a normal user to an administrator.
- Gain unauthorized access to administrative functionality.
- Perform privileged operations, including deleting user accounts.

---

## 🛡️ Mitigation

- **Implement Server-Side Authorization:** Verify whether the authenticated user has permission to access every requested account.
- **Prevent IDOR:** Never rely exclusively on user-controlled identifiers when retrieving sensitive resources.
- **Never Expose Existing Passwords:** Do not include passwords in HTML responses, even inside masked input fields.
- **Use Secure Password Hashing:** Store passwords using strong, salted password hashing algorithms rather than plaintext.
- **Require Reauthentication:** Ask users to provide their current password when performing sensitive account operations.
- **Apply Least Privilege:** Restrict administrative functionality to properly authorized users.

---

## 📚 Key Takeaways

This lab demonstrates how two security weaknesses can combine to compromise an administrator account.

The most important lesson is that **masking a password in an HTML input field does not make the password secure** if its actual value is exposed in the HTTP response.

By manipulating the `id` parameter, inspecting HTML responses, and retrieving the administrator's password, I was able to gain administrative access and delete the user `carlos`.

### Concepts Learned

- Horizontal Privilege Escalation
- IDOR (Insecure Direct Object Reference)
- Broken Access Control
- Parameter Manipulation
- Sensitive Information Disclosure
- HTML Source Inspection
- Password Disclosure
- Administrative Account Compromise
- Burp Suite Repeater

---

## 🏁 Conclusion

Successfully completed this Apprentice-level lab by exploiting an IDOR vulnerability in the account functionality and identifying password disclosure in the application's HTML response.

The exercise demonstrated why proper server-side authorization and secure handling of sensitive credentials are essential for protecting web applications.

**Lab Status: SOLVED ✅**

---
<p align="center">
  <b>Part of my PortSwigger Web Security Academy – Access Control Series</b>
  <br>
  <i>Learn • Exploit • Understand • Secure</i>
</p>

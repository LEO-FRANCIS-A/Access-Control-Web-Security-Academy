# Lab 11: Insecure Direct Object References (IDOR)

<p align="center">
  <img src="https://img.shields.io/badge/DIFFICULTY-APPRENTICE-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VULNERABILITY-ACCESS%20CONTROL-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-SOLVED-brightgreen?style=for-the-badge" />
</p>

---

## 📌 Lab Overview

This lab demonstrates an **Insecure Direct Object Reference (IDOR)** vulnerability in a live chat application.

The application stores user chat transcripts directly on the server's file system and provides access to them through static URLs.

However, the application does not properly verify whether the authenticated user is authorized to access a particular transcript.

Since the application uses predictable, sequential filenames, an attacker can manipulate the transcript identifier and retrieve conversations belonging to other users.

By exploiting this vulnerability, it is possible to access Carlos's private chat transcript, retrieve his password, and compromise his account.

### 🎯 Objective

Find the password belonging to the user `carlos` by exploiting the IDOR vulnerability in the transcript download functionality.

Use the recovered password to log in to Carlos's account.

### 🏷️ Lab Information

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Vulnerability | Insecure Direct Object References (IDOR) |
| Difficulty | Apprentice |
| Status | Solved |
| Target User | `carlos` |
| Tool Used | Burp Suite |

---

## 🛠️ Methodology

### 1. Accessing the Live Chat

After logging in to the application, I navigated to the **Live Chat** feature.

I started a conversation with the support chatbot, Hal Pline, to generate a chat transcript.

During the conversation, I attempted to obtain Carlos's password by directly asking the chatbot.

However, the chatbot did not provide the password.

After generating the conversation, I clicked the **View transcript** button to download the chat history.

**Screenshot – Live Chat Interaction**

![Live Chat Interaction](screenshots/Screenshot_09-Dec_14-37-36_5434.png)

### 2. Intercepting the Transcript Download Request

After clicking the View transcript button, the application generated a request to download the conversation.

I intercepted this request using Burp Suite and observed the following endpoint:

```http
GET /download-transcript/2.txt HTTP/2
```

The filename `2.txt` indicated that the application was using sequentially numbered filenames to identify individual chat transcripts.

I sent the request to **Burp Suite Repeater** to investigate how the application handled transcript retrieval.

### 3. Identifying the IDOR Vulnerability

Since the transcript filename appeared to follow a predictable numerical sequence, I decided to modify the requested filename.

The original request was:

```http
GET /download-transcript/2.txt HTTP/2
```

I changed the filename from `2.txt` to `1.txt`:

```http
GET /download-transcript/1.txt HTTP/2
```

I forwarded the modified request and examined the server's response.

The server returned another chat transcript successfully.

**Screenshot – Accessing the Initial Transcript (`2.txt`)**

![Initial Transcript Request](screenshots/Screenshot_09-Dec_14-33-26_8846.png)

### 4. Retrieving Carlos's Password

After modifying the transcript identifier, I examined the response body returned by the server.

The response contained a different conversation, which included a discussion about an account password.

By inspecting the transcript, I discovered the password belonging to Carlos.

This confirmed that the application allowed access to another user's private chat transcript simply by modifying the filename in the download URL.

The application was missing proper authorization checks when retrieving stored transcripts.

**Screenshot – Modified Transcript Request (`1.txt`) Revealing the Password**

![Modified Transcript Request and Password Disclosure](screenshots/Screenshot_09-Dec_14-36-43_27580.png)

### 5. Logging in as Carlos

After retrieving Carlos's password from the exposed transcript, I navigated to the application's login page.

I entered the recovered credentials:

```text
Username: carlos
Password: [Password retrieved from the transcript]
```

The application successfully authenticated me using Carlos's credentials.

**Screenshot – Logging in as Carlos**

![Login as Carlos](screenshots/Screenshot_09-Dec_14-38-35_12227.png)

### 6. Verifying Account Access and Completing the Lab

After successfully logging in, I was redirected to Carlos's **My Account** page.

The page confirmed that I was authenticated as `carlos`.

The Web Security Academy marked the lab as solved and displayed the following confirmation:

**Congratulations, you solved the lab!**

**Screenshot – Successful Lab Completion**

![Lab Successfully Solved](screenshots/Screenshot_09-Dec_14-38-43_30079.png)

---

## 🔍 Vulnerability Analysis

### Insecure Direct Object References (IDOR)

IDOR is an access control vulnerability that occurs when an application uses user-controlled input to directly access internal objects without properly verifying whether the requesting user is authorized to access them.

In this lab, the application used predictable filenames to retrieve chat transcripts:

```text
/download-transcript/1.txt
/download-transcript/2.txt
```

By changing the filename in the request, it was possible to retrieve another user's conversation.

The application failed to verify transcript ownership before returning the requested file.

### Root Cause

The primary security issue was the absence of server-side authorization checks when retrieving chat transcripts.

Although the application provided access to individual transcripts through static URLs, it did not properly restrict access to transcripts belonging to other users.

Predictable filenames made the vulnerability easier to exploit, but the fundamental issue was missing authorization enforcement.

---

## ⚠️ Security Impact

An attacker exploiting this vulnerability could potentially:

- Access private chat transcripts belonging to other users.
- Retrieve sensitive information disclosed during conversations.
- Obtain exposed credentials and confidential information.
- Compromise user accounts using stolen credentials.
- Access resources belonging to other authenticated users.

---

## 🛡️ Mitigation

To prevent IDOR vulnerabilities:

1. **Implement Server-Side Authorization:** Verify that the authenticated user has permission to access the requested transcript.
2. **Avoid Predictable Identifiers:** Use securely generated identifiers instead of sequential filenames.
3. **Enforce Ownership Checks:** Associate every transcript with its owner and validate ownership before returning the file.
4. **Restrict Direct File Access:** Do not expose unrestricted access to stored files through predictable URLs.
5. **Apply Least Privilege:** Ensure users can access only the resources they are authorized to view.
6. **Protect Sensitive Information:** Avoid storing or exposing passwords and other credentials in chat transcripts.

---

## 📚 Key Takeaways

This lab demonstrates how missing object-level authorization can expose sensitive user information.

The important lessons learned:

- IDOR vulnerabilities can expose private resources when applications fail to enforce authorization.
- Predictable resource identifiers make unauthorized access easier.
- Always inspect file download requests and investigate how resources are identified.
- Burp Suite Repeater is useful for testing whether modifying object references exposes unauthorized resources.
- Authentication alone does not guarantee authorization.
- Applications must verify access permissions for every requested resource.

### Concepts Learned

- Insecure Direct Object References (IDOR)
- Broken Access Control
- Object-Level Authorization
- Parameter Manipulation
- Predictable Resource Identifiers
- Sensitive Information Disclosure
- File Access Control
- Credential Exposure
- Burp Suite Repeater

---

## 🏁 Conclusion

Successfully completed this Apprentice-level lab by exploiting an IDOR vulnerability in the live chat transcript download functionality.

By manipulating the sequential transcript filename, I accessed another user's private conversation, recovered Carlos's password, and successfully logged in to his account.

This exercise reinforced the importance of implementing proper server-side authorization checks and protecting sensitive resources from unauthorized access.

**Lab Status: SOLVED ✅**

---

<p align="center">
  <b>Part of my PortSwigger Web Security Academy – Access Control Series</b>
  <br>
  <i>Learn • Exploit • Understand • Secure</i>
</p>

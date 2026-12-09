<div align="center">

# 🔐 Access Control

### Understanding Broken Access Control in Web Applications

![Web Security](https://img.shields.io/badge/Focus-Web%20Security-blue?style=for-the-badge)
![PortSwigger](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
![Learning](https://img.shields.io/badge/Approach-Hands--On-brightgreen?style=for-the-badge)

**What happens when an application fails to control who can access what?**

Welcome to my Access Control research and learning repository, where I explore how weaknesses in authorization mechanisms can expose sensitive information, bypass security restrictions, and allow unauthorized users to access privileged functionality.

[📚 Start Learning](https://portswigger.net/web-security/access-control) • [🔬 Explore the Vulnerabilities](https://portswigger.net/web-security/access-control) • [🛡️ Web Security Academy](https://portswigger.net/web-security)

</div>

---

## 👋 Welcome!

Imagine logging into a website where you can view your personal information, update your account, and perform different actions.

Your account is private, and you should only be able to access the resources and functionality you're authorized to use.

But what happens if you modify a user ID in a request and suddenly gain access to another user's information?

What if changing a request parameter allows you to become an administrator?

Or what if an application protects its administrative page but forgets to enforce access control on one of its administrative functions?

**That's Broken Access Control.**

This repository is dedicated to understanding Access Control vulnerabilities from the ground up, exploring how authorization mechanisms work, investigating different exploitation techniques, and learning how improperly implemented access restrictions can compromise web applications.

Through theoretical learning, practical experiments, and detailed lab documentation, this project explores the different ways attackers can bypass authorization controls.

---

## 🧠 What Is Access Control?

Access Control is a security mechanism that determines what an authenticated or unauthenticated user is allowed to access and which actions they are permitted to perform within an application.

It ensures that users can only interact with resources and functionality for which they have the appropriate permissions.

A properly implemented access control system considers:

- **Authentication:** Determines who the user is.
- **Session Management:** Maintains the user's authenticated session.
- **Authorization:** Determines what the user is allowed to do.
- **Access Control:** Enforces restrictions on resources, functionality, and operations.

When an application fails to enforce these restrictions correctly, users may gain access to resources or functionality beyond their intended permissions.

### Understanding the Difference

| Security Mechanism | Purpose |
|---|---|
| 🔑 Authentication | Verifies the identity of a user. |
| 🍪 Session Management | Maintains the user's authenticated state. |
| 🛡️ Authorization | Determines which actions a user is permitted to perform. |
| 🔒 Access Control | Enforces authorization restrictions throughout the application. |

**The important point:** Being authenticated does not mean a user is authorized to access every resource or perform every action.

---

## 🔍 How Does It Work?

Let's understand the concept through a simple example.

Suppose an application has two users:

| User | Role | Permissions |
|---|---|---|
| Alice | Administrator | Manage users, delete accounts, access admin functionality. |
| Bob | Regular User | View and update personal account information. |

When Bob logs in, the application should restrict him to the functionality permitted by his role.

However, imagine Bob discovers an administrative endpoint:

```http
GET /admin/deleteUser?id=123
```

If the application does not properly verify Bob's permissions before processing the request, he may be able to execute an administrative action.

This happens because the application relies on an insufficient access control mechanism.

### The Attack in Action

```mermaid
flowchart TD
    A["Regular User Logs In"] --> B["Accesses an Application Resource"]
    B --> C["Modifies Request or Accesses Restricted Endpoint"]
    C --> D["Application Receives Request"]
    D --> E{"Proper Authorization Check?"}
    E -->|No| F["Unauthorized Access Granted"]
    E -->|Yes| G["Request Denied"]
    F --> H["Sensitive Data or Privileged Functionality Exposed"]
```

**The important point:** Access control must be enforced on the server side for every sensitive request. Hiding buttons or restricting navigation in the frontend is not sufficient.

---

## 🧩 What Will You Explore?

Access Control vulnerabilities involve several important security concepts.

<details>
<summary>🔹 Vertical Privilege Escalation</summary>

Vertical privilege escalation occurs when a user gains access to functionality or permissions belonging to a higher-privileged user.

For example, a regular user may discover an administrative endpoint and access it without having administrator privileges.

This can happen when administrative functionality is not properly protected.

</details>

<details>
<summary>🔹 Horizontal Privilege Escalation</summary>

Horizontal privilege escalation occurs when a user gains access to resources belonging to another user who has the same level of privileges.

For example, a user modifies an account identifier in a request and accesses another user's private information.

Both users have the same role, but the application fails to verify resource ownership.

</details>

<details>
<summary>🔹 Insecure Direct Object References (IDOR)</summary>

IDOR occurs when an application exposes direct references to internal objects, such as user IDs, account IDs, or document IDs, without properly checking whether the requesting user is authorized to access them.

An attacker may manipulate these identifiers to access resources belonging to other users.

</details>

<details>
<summary>🔹 Unprotected Administrative Functionality</summary>

Administrative functionality should only be accessible to authorized administrators.

If an application exposes administrative endpoints without enforcing proper authorization, regular users may be able to access privileged operations.

</details>

<details>
<summary>🔹 User-Controlled Access Control Parameters</summary>

Some applications make authorization decisions using request parameters, cookies, or other user-controlled values.

If these values can be modified without proper server-side validation, attackers may manipulate their roles or permissions.

</details>

<details>
<summary>🔹 URL-Based and Method-Based Access Control</summary>

Applications may enforce restrictions based on URL paths or HTTP methods.

If these checks are implemented inconsistently, attackers may bypass them by modifying request paths, using alternative headers, or changing HTTP methods.

</details>

<details>
<summary>🔹 Multi-Step Process Vulnerabilities</summary>

Sensitive operations often involve multiple steps.

If access control is enforced on only some steps of a process, an attacker may directly access a later step without completing the required authorization checks.

</details>

<details>
<summary>🔹 Referer-Based Access Control</summary>

Some applications use the HTTP `Referer` header to determine whether a request originated from an authorized page.

Because this header can be manipulated by clients, relying on it as an authorization mechanism can allow attackers to bypass access restrictions.

</details>

---

## 🎯 Why Does This Matter?

Broken Access Control is one of the most serious categories of web application security vulnerabilities.

When authorization mechanisms fail, attackers may gain access to functionality and information that should remain restricted.

Successful exploitation may lead to:

- 🔓 Unauthorized access to sensitive information.
- 👤 Exposure of other users' personal data.
- ⬆️ Vertical privilege escalation.
- ↔️ Horizontal privilege escalation.
- 🛠️ Unauthorized administrative functionality.
- 🗑️ Unauthorized modification or deletion of resources.
- 🔑 Exposure of sensitive account information and credentials.
- ⚠️ Compromise of application functionality and user accounts.

Access Control vulnerabilities demonstrate why authentication alone is not enough to secure an application.

Every sensitive operation must verify whether the requesting user is actually authorized to perform it.

---

## 🧪 Practical Labs & Experiments

Theory becomes more meaningful when you can reproduce vulnerabilities yourself.

This section contains my hands-on experiments from **PortSwigger Web Security Academy**, documenting different Access Control vulnerabilities, their exploitation methodologies, request manipulation techniques, observations, and key takeaways.

**Progress: 13/13 Labs Completed** 🟢

| # | Lab | Difficulty | Status |
|---|---|---|---|
| 01 | [Unprotected admin functionality](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2001%20) | Apprentice | 🟢 Solved |
| 02 | [Unprotected admin functionality with unpredictable URL](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2002) | Apprentice | 🟢 Solved |
| 03 | [User role controlled by request parameter](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2003) | Apprentice | 🟢 Solved |
| 04 | [User role can be modified in user profile](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2004) | Apprentice | 🟢 Solved |
| 05 | [URL-based access control can be circumvented](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2005) | Practitioner | 🟢 Solved |
| 06 | [Method-based access control can be circumvented](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2006) | Practitioner | 🟢 Solved |
| 07 | [User ID controlled by request parameter](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2007) | Apprentice | 🟢 Solved |
| 08 | [User ID controlled by request parameter, with unpredictable user IDs](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2008) | Apprentice | 🟢 Solved |
| 09 | [User ID controlled by request parameter with data leakage in redirect](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2009) | Apprentice | 🟢 Solved |
| 10 | [User ID controlled by request parameter with password disclosure](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2010) | Apprentice | 🟢 Solved |
| 11 | [Insecure direct object references](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2011) | Apprentice | 🟢 Solved |
| 12 | [Multi-step process with no access control on one step](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2012) | Practitioner | 🟢 Solved |
| 13 | [Referer-based access control](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Lab%20-%2013) | Practitioner | 🟢 Solved |

<details>
<summary>🔍 Explore the experiments</summary>

**Lab 01 — Unprotected Admin Functionality**

Investigating how exposed administrative functionality can allow unauthorized users to perform privileged actions.

**Lab 02 — Unprotected Admin Functionality with Unpredictable URL**

Understanding how discovering an unpredictable administrative URL can expose functionality when proper authorization checks are missing.

**Lab 03 — User Role Controlled by Request Parameter**

Exploring how manipulating a user-controlled request parameter can allow privilege escalation.

**Lab 04 — User Role Can Be Modified in User Profile**

Investigating how insecure profile update functionality can allow users to modify their own roles.

**Lab 05 — URL-Based Access Control Can Be Circumvented**

Understanding how URL-based access restrictions can be bypassed through alternative request paths and headers.

**Lab 06 — Method-Based Access Control Can Be Circumvented**

Investigating how inconsistent authorization checks across HTTP methods can allow restricted operations to be performed.

**Lab 07 — User ID Controlled by Request Parameter**

Exploring how manipulating user identifiers can allow horizontal privilege escalation and unauthorized access to another user's information.

**Lab 08 — User ID Controlled by Request Parameter, with Unpredictable User IDs**

Understanding how access control weaknesses can remain exploitable even when user identifiers are difficult to predict.

**Lab 09 — User ID Controlled by Request Parameter with Data Leakage in Redirect**

Investigating how sensitive information may be exposed through application responses and redirect behavior.

**Lab 10 — User ID Controlled by Request Parameter with Password Disclosure**

Exploring how insecure access control and password disclosure can expose sensitive account credentials.

**Lab 11 — Insecure Direct Object References**

Understanding how direct references to application objects can be manipulated to access unauthorized resources.

**Lab 12 — Multi-Step Process with No Access Control on One Step**

Investigating how missing authorization checks in one stage of a multi-step process can allow users to bypass restrictions.

**Lab 13 — Referer-Based Access Control**

Understanding why relying on the HTTP `Referer` header for authorization decisions can allow access control bypasses.

</details>

---

## 📝 Handwritten Notes & Study Material

Understanding a vulnerability is important, but being able to explain its underlying mechanism is equally important.

Alongside the practical labs, I maintain **separate handwritten notes for each lab**, documenting the concepts, request analysis, exploitation process, observations, and important takeaways.

These notes serve as an additional learning resource and help reinforce the concepts covered during each practical exercise.

### 📖 Individual Lab Notes

- Handwritten notes are maintained separately for individual labs.
- Each set of notes focuses on the concepts and techniques explored in that particular lab.
- The notes provide a way to revise the vulnerability without having to repeat the entire practical exercise.

### 📚 Consolidated Access Control Notes

Alongside the individual handwritten notes, I've combined my Access Control study material into **one consolidated PDF**.

This document brings together the concepts and practical knowledge covered throughout my Access Control learning journey.

The PDF includes:

- Access Control fundamentals.
- Important concepts and vulnerability categories.
- Detailed explanations of the individual labs.
- Exploitation techniques and request analysis.
- Important observations and key takeaways.

The goal is to have a single study resource that brings together the theoretical concepts and practical labs covered in this repository.

<div align="center">

### 📖 Access Control — Consolidated Notes

[![Read PDF](https://img.shields.io/badge/READ-CONSOLIDATED%20NOTES-red?style=for-the-badge&logo=adobeacrobatreader)](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/blob/main/consolidated_notes.pdf)

**Status:** 🟢 Available — PDF uploaded to the repository.

</div>

---

## 🛡️ Access Control Prevention

Understanding how to exploit Access Control vulnerabilities is important, but knowing how to prevent them is equally essential.

This section focuses on the defensive side of Access Control, covering security principles, secure authorization practices, and techniques for preventing Broken Access Control vulnerabilities in web applications.

Explore the prevention guide to understand how to:

- Implement proper authorization mechanisms.
- Apply the Principle of Least Privilege.
- Enforce access restrictions on every request.
- Prevent privilege escalation and unauthorized resource access.
- Follow secure development practices.
- Audit and test access control mechanisms.

<div align="center">

### 🔐 Learn How to Prevent Access Control Vulnerabilities

[![Explore Prevention Guide](https://img.shields.io/badge/EXPLORE-ACCESS%20CONTROL%20PREVENTION-green?style=for-the-badge&logo=github)](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Prevention)

[📖 Read the Prevention Guide](https://github.com/LEO-FRANCIS-A/Access-Control-Web-Security-Academy/tree/main/Prevention)

</div>

---

## 🔬 Core Technical Areas

This project explores the following concepts:

### 1. Access Control Fundamentals

Understanding authentication, authorization, access control policies, and how applications enforce user permissions.

### 2. Privilege Escalation

Investigating vertical and horizontal privilege escalation and understanding how authorization weaknesses allow users to exceed their intended permissions.

### 3. Administrative Functionality

Exploring exposed administrative endpoints, unpredictable URLs, and missing authorization checks.

### 4. User Role Manipulation

Investigating how request parameters, cookies, and profile update functionality can affect role-based access control.

### 5. URL-Based Access Control

Understanding how URL restrictions work and how alternative paths and HTTP headers can affect authorization decisions.

### 6. HTTP Method-Based Access Control

Investigating inconsistent authorization enforcement across different HTTP methods, including GET and POST.

### 7. User ID Manipulation

Exploring how user-controlled identifiers can expose resources belonging to other users.

### 8. Insecure Direct Object References

Understanding how applications expose direct references to internal objects and why ownership validation is essential.

### 9. Multi-Step Authorization

Investigating how missing access control checks at individual stages of a process can create security vulnerabilities.

### 10. Referer-Based Authorization

Understanding the limitations of using client-controlled HTTP headers as a basis for access control decisions.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Burp Suite | Intercepting and analyzing HTTP traffic. |
| Burp Proxy | Monitoring application requests and responses. |
| Burp Repeater | Modifying and testing HTTP requests manually. |
| Burp Intruder | Automating request manipulation and parameter testing. |
| Browser Developer Tools | Inspecting application behavior, network requests, and HTTP headers. |
| HTTP Methods | Understanding and testing GET, POST, and other request methods. |
| PortSwigger Web Security Academy | Practical vulnerability training and controlled exploitation environments. |

---

## 🚀 The Learning Journey

This repository is built around a hands-on learning approach.

Rather than simply collecting payloads or completing labs, the objective is to understand the reasoning behind each vulnerability.

1. **Understand** — Learn how access control and authorization mechanisms work.
2. **Investigate** — Examine application behavior, requests, responses, and authorization decisions.
3. **Identify** — Discover missing or incorrectly implemented access control checks.
4. **Exploit** — Reproduce vulnerabilities in controlled lab environments.
5. **Analyze** — Understand the security impact of successful exploitation.
6. **Defend** — Explore appropriate authorization checks and mitigation strategies.

Every practical exercise contributes to a deeper understanding of web application security and the importance of correctly enforcing authorization.

---

## 📚 Start Learning

Ready to explore Access Control vulnerabilities?

PortSwigger Web Security Academy provides structured learning materials and interactive labs to help you understand and practice different access control vulnerabilities.

<div align="center">

### 🔬 Access Control — Web Security Academy

[![Start Learning](https://img.shields.io/badge/START%20LEARNING-PortSwigger%20Academy-orange?style=for-the-badge&logo=portswigger)](https://portswigger.net/web-security/access-control)

[Explore the Official Access Control Documentation](https://portswigger.net/web-security/access-control)

</div>

---

## 🛡️ The Bigger Picture

Web application security isn't just about verifying who can log in.

It is equally important to determine what each user can access, which actions they can perform, and whether those permissions are correctly enforced throughout the application.

Broken Access Control demonstrates how a small authorization mistake can expose sensitive information or grant unauthorized privileges.

**Verify the identity. Enforce the permissions. Never trust client-side authorization.**

---

<div align="center">

### 💻 Learn. Experiment. Understand. Secure.

**Thanks for visiting!**

If you're interested in web application security, feel free to explore this repository and follow the learning journey.

![Made for Learning](https://img.shields.io/badge/Made%20For-Cybersecurity%20Learning-blue?style=flat-square)
![Web Security](https://img.shields.io/badge/Domain-Web%20Application%20Security-green?style=flat-square)

</div>

---

### ⚠️ Disclaimer

This repository is maintained strictly for educational and cybersecurity research purposes.

All practical exploitation activities are performed within PortSwigger Web Security Academy's intentionally vulnerable lab environments.

Never perform security testing against systems without explicit authorization.

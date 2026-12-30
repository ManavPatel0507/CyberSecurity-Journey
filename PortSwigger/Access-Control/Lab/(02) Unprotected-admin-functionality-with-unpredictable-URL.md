# Lab 2: Unprotected Admin Functionality with Unpredictable URL

**Platform:** PortSwigger Web Security Academy  
**Topic:** Access Control  
**Difficulty:** Apprentice  
**Status:** Solved

---

## 1. Lab Objective

The application contains an unprotected admin panel located at an unpredictable URL.

However, the location of the admin panel is disclosed somewhere within the application.

**Goal:** Discover the admin panel URL, access it without administrator authentication, and delete the user `carlos`.

## 2. Vulnerability Explained

This lab demonstrates **Broken Access Control due to missing authorization checks**.

Unlike the previous lab, where the admin panel location was disclosed through `robots.txt`, this lab hides the admin panel behind an unpredictable URL.

However, the application accidentally reveals its location through JavaScript included in the HTML response.

### What is an HTML Source Code?

HTML source code contains the structure and content of a webpage. It may also include JavaScript code that runs in the user's browser.

Developers sometimes accidentally expose sensitive information, internal paths, or API endpoints in their HTML and JavaScript files.

For example:

```html
<script>
    var adminPanelUrl = "/admin-secret-panel-123";
</script>
```

In this example, the admin panel URL is exposed through a JavaScript variable.

Anyone who inspects the page source can discover this endpoint.

**Important:** JavaScript running in the browser is not secret. Users can inspect the HTML and JavaScript delivered to their browsers.

## 3. Lab Solution (Step-by-Step)

### Step 1: Open the Lab

Access the PortSwigger lab using the provided lab URL.

### Step 2: Inspect the HTML Response

Open the lab homepage.

You can inspect the HTML response using either:

- Browser Developer Tools (`F12` → Elements or Sources).
- Burp Suite → Proxy → HTTP history → Select the homepage request → Response.

### Step 3: Find the JavaScript

While inspecting the HTML response, look for an additional `<script>` tag.

The script contains information that discloses the location of the admin panel.

Example of what an exposed script might look like:

```html
<script>
    // Admin panel location disclosed here
</script>
```

The actual script in the lab reveals the unpredictable admin panel URL.

### Step 4: Access the Admin Panel

Copy the disclosed admin panel path and append it to the lab's base URL.

For example:

```text
https://LAB-ID.web-security-academy.net/ADMIN-PANEL-PATH
```

Replace `ADMIN-PANEL-PATH` with the actual path discovered in the HTML response.

The administrative panel should open without requiring administrator authentication.

### Step 5: Delete the User

1. Locate the user `carlos`.
2. Click the corresponding **Delete** option.
3. The lab is successfully solved.

## 4. Root Cause

The application has two security weaknesses:

1. **Information Disclosure:** The admin panel's unpredictable URL is exposed through JavaScript in the HTML response.
2. **Missing Authorization:** The application does not verify whether the requesting user has administrator privileges before allowing access to the admin panel.

The unpredictable URL only makes endpoint discovery more difficult. It does not provide actual access control.

## 5. Impact

An attacker may be able to:

- Discover hidden administrative endpoints.
- Access administrative functionality without authorization.
- Delete or modify user accounts.
- Perform other administrative operations exposed by the panel.

The actual impact depends on the functionality available in the admin panel.

## 6. Prevention

1. **Implement Server-Side Authorization:** Verify administrator permissions before processing sensitive requests.
2. **Avoid Exposing Sensitive Information:** Do not unnecessarily disclose internal endpoints or sensitive information in HTML and JavaScript.
3. **Never Rely on Unpredictable URLs:** Random or difficult-to-guess URLs are not a replacement for authorization.
4. **Use Role-Based Access Control (RBAC):** Restrict administrative functionality to authorized users.
5. **Test Direct Endpoint Access:** Verify that unauthorized users cannot access administrative endpoints even if they know the URL.

## 7. Key Takeaways

| Concept | Description |
|---|---|
| Vulnerability | Unprotected Admin Functionality |
| Security Category | Broken Access Control |
| Discovery Method | Inspecting HTML and JavaScript |
| Information Source | Additional `<script>` tag |
| Admin URL | Unpredictable URL disclosed in JavaScript |
| Root Cause | Missing server-side authorization |
| Impact | Unauthorized administrative access |
| Prevention | Server-side authorization checks |

## 8. Important Concepts to Remember

- Always inspect HTML responses when testing web applications.
- JavaScript code delivered to the browser is publicly accessible to the user.
- Hidden or unpredictable URLs do not provide security.
- Burp Suite can be used to inspect HTTP responses and identify exposed endpoints.
- Information disclosure and broken access control can exist together.
- Authorization must be enforced on the server side.

---

**Main Lesson:** An unpredictable admin URL does not make an application secure if the URL is exposed through client-side JavaScript and the server does not enforce proper authorization.

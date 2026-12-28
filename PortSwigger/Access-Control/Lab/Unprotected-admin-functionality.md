# Lab 1: Unprotected Admin Functionality

**Platform:** PortSwigger Web Security Academy  
**Topic:** Access Control  
**Difficulty:** Apprentice  
**Status:** Solved

---

## 1. Lab Objective

The application contains an unprotected admin panel.

**Goal:** Delete the user `carlos` by accessing the administrative panel without administrator authentication.

## 2. What is Access Control?

Access control determines what resources and functionalities a user can access based on their permissions.

For example:

- **Normal User:** Can access their own profile and account.
- **Administrator:** Can manage users and access administrative functionality.

**Broken Access Control** occurs when an application fails to properly enforce these permissions, allowing users to access resources or perform actions they are not authorized to perform.

## 3. Vulnerability Explained

The lab contains an administrative panel that does not require administrator authentication or authorization.

The application also exposes the admin panel's location through its `robots.txt` file.

### What is robots.txt?

`robots.txt` is a publicly accessible file that provides instructions to web crawlers about which parts of a website they should or should not crawl.

Example:

```text
User-agent: *
Disallow: /administrator-panel
```

Here:

- `User-agent: *` applies the instructions to all crawlers.
- `Disallow: /administrator-panel` tells crawlers not to crawl this directory.
- However, anyone can read this file and discover the hidden endpoint.

**Important:** `robots.txt` does not provide access protection. It only gives crawling instructions to search engines.

## 4. Lab Solution (Step-by-Step)

### Step 1: Open the Lab

Access the PortSwigger lab using the provided lab URL.

### Step 2: Find robots.txt

Append `/robots.txt` to the lab URL.

```text
https://LAB-ID.web-security-academy.net/robots.txt
```

### Step 3: Identify the Admin Panel

The `robots.txt` file reveals the following path:

```text
Disallow: /administrator-panel
```

This exposes the location of the administrative panel.

### Step 4: Access the Admin Panel

Replace `/robots.txt` in the URL with `/administrator-panel`.

```text
https://LAB-ID.web-security-academy.net/administrator-panel
```

The admin panel is accessible without administrator authentication.

### Step 5: Delete the User

1. Locate the user `carlos`.
2. Click the corresponding **Delete** option.
3. The lab is successfully solved.

## 5. Root Cause

The application does not perform proper server-side authorization checks before allowing access to administrative functionality.

It relies on the admin URL being difficult to discover instead of verifying whether the requesting user has administrator privileges.

This is an example of **Security Through Obscurity**, which is not a reliable security mechanism.

## 6. Impact

An attacker may be able to:

- Access administrative functionality without authorization.
- Delete or modify user accounts.
- Perform administrative actions without having administrator privileges.

The actual impact depends on the functionality exposed by the admin panel.

## 7. Prevention

1. **Server-Side Authorization:** Verify user permissions on every sensitive request.
2. **Role-Based Access Control (RBAC):** Allow administrative operations only to authorized roles.
3. **Do Not Rely on Hidden URLs:** Hiding an endpoint does not make it secure.
4. **Restrict Administrative Endpoints:** Return `403 Forbidden` when unauthorized users attempt to access restricted functionality.
5. **Regular Security Testing:** Test administrative endpoints for missing authorization checks.

## 8. Key Takeaways

| Concept | Description |
|---|---|
| Vulnerability | Unprotected Admin Functionality |
| Security Category | Broken Access Control |
| Discovery Method | `robots.txt` |
| Exposed Endpoint | `/administrator-panel` |
| Root Cause | Missing server-side authorization |
| Impact | Unauthorized administrative access |
| Prevention | Proper server-side access control |

## 9. Important Concepts to Remember

- `robots.txt` is publicly accessible and should never be treated as a security mechanism.
- Hidden URLs can still be discovered by attackers.
- Authentication and authorization are different:
  - **Authentication:** Determines who you are.
  - **Authorization:** Determines what you are allowed to do.
- Every sensitive endpoint must enforce authorization on the server side.

---

**Main Lesson:** Never rely on obscurity to protect administrative functionality. Always implement proper server-side authorization checks.

# Lab 3: User Role Controlled by Request Parameter

**Platform:** PortSwigger Web Security Academy  
**Topic:** Access Control  
**Difficulty:** Apprentice  
**Status:** Solved

---

## 1. Lab Objective

The application contains an admin panel at `/admin`.

The application identifies administrators using a cookie named `Admin`. However, this cookie can be modified by the user.

**Goal:** Access the admin panel by modifying the cookie and delete the user `carlos`.

**Login Credentials:**

```text
Username: wiener
Password: peter
```

## 2. Vulnerability Explained

This lab demonstrates **Broken Access Control through a forgeable cookie**.

A cookie is a small piece of data stored in the browser and sent to the server with HTTP requests.

Web applications commonly use cookies to maintain sessions and store user-related information.

In this lab, the application uses the following cookie to identify administrators:

```http
Cookie: Admin=false
```

The problem is that the application trusts the value of this cookie to determine whether a user has administrator privileges.

Since cookies are controlled by the client, a user can modify the value:

```http
Cookie: Admin=true
```

If the server trusts this modified value without independently verifying the user's permissions, a normal user can gain administrative access.

**Important:** Authorization decisions should never depend on an untrusted client-controlled cookie.

## 3. Lab Solution (Step-by-Step)

### Step 1: Open the Lab

Access the PortSwigger lab using the provided URL.

### Step 2: Try Accessing the Admin Panel

Navigate to:

```text
https://LAB-ID.web-security-academy.net/admin
```

Observe that access is denied because you are not an administrator.

### Step 3: Log In to Your Account

Navigate to the login page and log in using:

```text
Username: wiener
Password: peter
```

### Step 4: Intercept the Login Response in Burp Suite

1. Open Burp Suite.
2. Go to **Proxy → Intercept**.
3. Turn interception ON.
4. Enable response interception in the Proxy settings.
5. Submit the login form in the browser.
6. Forward the login request.

Now inspect the server's login response.

### Step 5: Modify the Admin Cookie

The response contains a `Set-Cookie` header:

```http
Set-Cookie: Admin=false
```

Change its value to:

```http
Set-Cookie: Admin=true
```

Forward the modified response to the browser.

The browser now stores the modified cookie.

### Step 6: Access the Admin Panel

Navigate to:

```text
/admin
```

The admin panel should now be accessible.

### Step 7: Delete the User

1. Locate the user `carlos`.
2. Click the corresponding **Delete** option.
3. Confirm that the lab is solved.

## 4. Important Observation: Modify Admin Cookie in Every Request

**My observation during the lab:** I had to ensure that `Admin=true` was present in every relevant request.

Changing the cookie in the login response alone was not sufficient if subsequent requests contained or reverted to `Admin=false`.

For example:

**Original request:**

```http
GET /admin HTTP/2
Host: LAB-ID.web-security-academy.net
Cookie: Admin=false
```

**Modified request:**

```http
GET /admin HTTP/2
Host: LAB-ID.web-security-academy.net
Cookie: Admin=true
```

The same modification was required for subsequent administrative requests, including the request used to delete `carlos`, whenever the cookie was present.

### Burp Suite Tip

When testing this type of vulnerability:

- Inspect the `Cookie` header in every relevant request.
- Check whether the browser or application overwrites the modified cookie.
- If necessary, intercept subsequent requests and change `Admin=false` to `Admin=true`.
- Make sure the final deletion request also contains the modified cookie.

**Key point:** The server checks the cookie on individual requests, so the modified value must be sent with every relevant request.

## 5. Root Cause

The application relies on a client-controlled cookie to determine whether a user has administrator privileges.

Instead of validating the user's role using trusted server-side session information, it trusts a value that the user can modify.

This allows an ordinary user to change:

```text
Admin=false
```

to:

```text
Admin=true
```

and gain unauthorized administrative access.

## 6. Impact

An attacker may be able to:

- Escalate privileges from a normal user to an administrator.
- Access restricted administrative pages.
- Delete or modify other user accounts.
- Perform unauthorized administrative operations.

This vulnerability can result in **Privilege Escalation**.

## 7. Prevention

1. **Server-Side Authorization:** Store and verify user roles on the server instead of trusting client-controlled values.
2. **Secure Session Management:** Use secure session identifiers that reference server-side session information.
3. **Validate Every Request:** Check the user's permissions before performing sensitive operations.
4. **Do Not Trust Client Input:** Never rely on cookies, URL parameters, or request headers alone for authorization decisions.
5. **Use Role-Based Access Control (RBAC):** Ensure that only authorized administrator accounts can perform administrative actions.

## 8. Key Takeaways

| Concept | Description |
|---|---|
| Vulnerability | User Role Controlled by Request Parameter |
| Security Category | Broken Access Control |
| Discovery Method | Inspecting and modifying cookies |
| Cookie Name | `Admin` |
| Original Value | `false` |
| Modified Value | `true` |
| Root Cause | Trusting client-controlled role information |
| Security Impact | Privilege Escalation |
| Prevention | Server-side role verification |

## 9. Important Concepts to Remember

- Cookies are stored on the client side and can be modified.
- Never trust a cookie to determine authorization without server-side validation.
- `Set-Cookie` is used by the server to instruct the browser to store a cookie.
- `Cookie` is used by the browser to send stored cookies to the server.
- Inspect both HTTP requests and responses in Burp Suite.
- Authorization must be checked on every sensitive request.
- Changing a role-related cookie from `false` to `true` can expose privilege escalation vulnerabilities when the server trusts that value.

---

**Main Lesson:** Never trust client-controlled cookies for authorization. User roles and permissions must be verified using trusted server-side information on every relevant request.

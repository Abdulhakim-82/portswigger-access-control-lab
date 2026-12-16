# PortSwigger Lab Write-Up: User Role Controlled by Request Parameter

## 1. Lab Overview
* **Lab Name:** User role controlled by request parameter
* **Category:** Access Control Vulnerabilities (Vertical Privilege Escalation)
* **Difficulty:** Apprentice
* **Tools Used:** Burp Suite Community Edition (Proxy & Repeater), Built-in Chromium Browser
* **Objective:** Exploit a broken access control mechanism where administrative privileges are determined by a user-controllable cookie, access the `/admin` panel, and delete the user `carlos`.

---

## 2. Vulnerability Analysis
During normal authentication, the application sets a cookie named `Admin` with a value of `false` (`Cookie: Admin=false; session=...`). Because the web server relies directly on this client-side cookie value without verifying the user's true role on the server side, an attacker can modify `Admin=false` to `Admin=true` to gain full administrative privileges.

---

## 3. Step-by-Step Methodology & Exploitation

### Step 1: Reconnaissance & Normal Login
1. Opened the lab environment using Burp Suite's built-in browser with **Proxy Intercept** turned off.
2. Navigated to **My account** and logged in with the provided low-privilege credentials (`wiener:peter`).
3. Located the `GET /my-account?id=wiener` request in **Proxy -> HTTP history** and sent it to **Burp Repeater** (`Ctrl + R`).
4. Inspected the request headers and identified the `Admin=false` cookie parameter.

<img width="682" height="337" alt="image" src="https://github.com/user-attachments/assets/ac4fbd89-9046-4092-8b6b-83bcf0989ef2" />


### Step 2: Privilege Escalation to Admin Panel (`/admin`)
1. In **Burp Repeater**, modified the HTTP request path from `GET /my-account?id=wiener HTTP/2` to `GET /admin HTTP/2`.
2. Changed the `Admin` cookie value from `false` to `true`:
   ```http
   GET /admin HTTP/2
   Host: <lab-id>.web-security-academy.net
   Cookie: Admin=true; session=<session-token>
   ```
3. Sent the request and received an `HTTP/2 200 OK` response containing the HTML source code of the admin panel, revealing the endpoint to delete users: `/admin/delete?username=carlos`.

<img width="1197" height="369" alt="image" src="https://github.com/user-attachments/assets/ec0cf350-5ced-46cc-a1c6-9e9a79a5a5cf" />


### Step 3: Deleting User `carlos`
1. Updated the request line in Burp Repeater to target the deletion endpoint while keeping `Admin=true` in the cookie header:
   ```http
   GET /admin/delete?username=carlos HTTP/2
   ```
2. Sent the request, resulting in a `302 Found` redirect response.
3. Refreshed the lab page in the browser, confirming that `carlos` was deleted and the lab was successfully solved.

<img width="1810" height="459" alt="image" src="https://github.com/user-attachments/assets/5d556009-660e-488b-8e5f-aa4e282c8ec3" />


---

## 4. Impact & Remediation
* **Impact:** Any authenticated regular user can escalate their privileges to administrator, exposing sensitive administrative functions and allowing unauthorized user deletion or data modification.
* **Remediation:** Never trust client-side cookies, parameters, or headers to enforce authorization. User roles and permissions should be stored securely on the server side (tied to an authenticated session ID) and validated on every privileged request.

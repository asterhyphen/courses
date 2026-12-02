# Step-by-Step Guide to Exploit Security Misconfigurations on OWASP Juice Shop

## Prerequisites

- Kali Linux powered on
- OWASP Juice Shop Docker instance running
- Firefox browser on Kali Linux
- Burp Suite installed and configured with FoxyProxy

---

## Step 1: Access the OWASP Juice Shop Score Board

- Open Firefox on Kali Linux.
- Navigate to the OWASP Juice Shop Score Board.
- Use the filter to display only **Security Misconfiguration** challenges.

---

## Step 2: Set Up Burp Suite Proxy

- Ensure FoxyProxy is set to use Burp Suite as the proxy server.
- Open Burp Suite and enable **Intercept**.

---

## Step 3: Capture a Web Request

- On OWASP Juice Shop, go to the home page.
- Click on any product to generate a web request.
- Burp Suite will capture the request via the Intercept feature.

---

## Step 4: Modify the HTTP Request

- Look for a GET request similar to: `GET /rest HTTP/1.1`.
- Send this request to the **Repeater** tab in Burp Suite.
- In Repeater, modify the request path by appending a fake path, e.g., `GET /rest/fakepath HTTP/1.1`.
- Click **Send** to forward the modified request.

---

## Step 5: Analyze the Response

- Observe the response from the server.
- You should see an HTTP 500 Internal Server Error.
- The error message may reveal sensitive information about the web application.

---

## Step 6: Complete the Error Handling Challenge

- Go back to the Intercept tab.
- Modify the HTTP GET header to `GET /rest/fakepath HTTP/1.1`.
- Forward the request.
- This completes the challenge related to provoking an error.

---

## Step 7: Create a New User Account

- Go to `http://localhost:3000/#/register`.
- Register a new user account.
- Log in with the new account.

---

## Step 8: Upload an Unsupported File Type

- Navigate to `http://localhost:3000/#/complain`.
- Right-click on the page and select **Inspect**.
- In the Inspector tab, search for `accept` to find allowed file types (e.g., `.pdf`, `.zip`).
- Create a new file with an unsupported extension, e.g., `.xml`:
    ```bash
    touch /home/kali/Desktop/complain.xml
    ```
    - On the complaint form, click **Browse** and select **All Files** to upload the `.xml` file.
- Fill in the necessary fields and submit the form.

---

Step 9: Observe the Result

- The web application accepts the unsupported `.xml` file.
- This indicates a security misconfiguration that can be exploited.

---
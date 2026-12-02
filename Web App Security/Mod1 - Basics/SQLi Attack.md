# SQL Injection Attack Exercise on OWASP Juice Shop

## Prerequisites
sudo docker run --rm -p 3000:3000 bkimminich/juice-shop
- Kali Linux powered on
- Burp Suite installed and configured
- OWASP Juice Shop Docker instance running
- Firefox browser on Kali Linux with FoxyProxy configured for Burp Suite proxy

## Steps

1. **Start OWASP Juice Shop**
    
    - Open Terminal on Kali Linux.
    - Start the OWASP Juice Shop Docker instance.
2. **Access OWASP Juice Shop Score Board**
    
    - Open Firefox.
    - Navigate to the OWASP Juice Shop Score Board.
    - Filter challenges by "Injection" attacks.
    - Select all star icons and Injection category.
3. **Configure Burp Suite**
    
    - Ensure FoxyProxy is set to use Burp Suite proxy.
    - Launch Burp Suite.
    - Turn on "Intercept" to capture web requests.
4. **Simulate Login Attempt**
    
    - In Firefox, go to OWASP Juice Shop web application.
    - Click on Account | Login.
    - Enter any email and password.
    - Submit the login form.
5. **Capture and Send Request to Repeater**
    
    - In Burp Suite, go to the Intercept tab.
    - Right-click the captured HTTP POST request.
    - Select "Send to Repeater".
6. **Send Original Request**
    
    - Go to the Repeater tab.
    - Click "Send" to forward the request.
    - Observe the response (likely login failed).
7. **Test for SQL Injection Vulnerability**
    
    - In the Repeater request, modify the email field by adding a single quote `'` at the end.
    - Example: `fake@email.local'`
    - Click "Send".
    - Check for SQL error in the response indicating vulnerability.
8. **Craft SQL Injection Payload**
    
    - Modify the email field with the payload:
        
        ```
        fake@email.local' OR 1=1; --
        ```
        
    - This payload bypasses password check by making the condition always true.
9. **Send Injection Payload**
    
    - Click "Send" in Repeater.
    - Observe the response for an authentication token.

10. **Complete Login**
    - Forward any additional requests intercepted by Burp Suite.
    - Access the admin account on OWASP Juice Shop.

## Additional Resources

- OWASP Injection Documentation: [https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/)
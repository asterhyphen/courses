# Broken Access Controls in Web Applications

This section focuses on understanding and exploiting broken access control vulnerabilities in web applications, demonstrating the associated security risks and practical penetration testing techniques.

## Concept of Broken Access Controls

- Broken access controls allow both authenticated and unauthenticated users to perform unauthorized actions on web applications or systems.
- Implementing proper access controls restricts unauthorized users from accessing sensitive directories and confidential data.

## Common Issues with Pre-Built Frameworks

- Many organizations use pre-built web application frameworks that come with default security configurations.
- If these frameworks are implemented without following best security practices, attackers can exploit broken access control mechanisms to gain unauthorized access.

## Hands-On Exercise Using OWASP Juice Shop

- The exercise involves using Kali Linux and the OWASP Juice Shop Docker instance to explore broken access control vulnerabilities.
- Using Burp Suite proxy, learners intercept HTTP requests, modify them to access restricted administrative sections, and observe successful unauthorized access indicated by HTTP 200 status codes.

## Practical Steps Demonstrated

- Logging in as an administrator user and capturing HTTP GET requests with Burp Suite.
- Modifying requests to retrieve restricted resources such as the `/administration/` directory.
- Accessing hidden administrative pages directly via the browser URL to complete challenges.

## Additional Learning and Challenges

- After gaining administrative access, learners can perform actions like deleting customer feedback to explore further vulnerabilities.
- Encouragement to attempt additional challenges to deepen skills in discovering and exploiting web application vulnerabilities.

## Further Resources and Next Topics

- Reference to official OWASP documentation on broken access control for more detailed understanding.
- Introduction to upcoming topics such as cryptographic failures in web applications.
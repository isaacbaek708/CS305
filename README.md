# CS 305 – Software Security

## Artemis Financial – Project Two

### Project Summary

Artemis Financial is a financial consulting company that provides services related to savings, retirement, investments, and insurance. The company wanted to improve the security of its web application and better protect sensitive financial information. For this project, I worked on implementing secure communications, generating a checksum, and reviewing the application for vulnerabilities.

### Reflection

**1. Identifying Security Vulnerabilities**

One thing I did well was using OWASP Dependency-Check to identify vulnerabilities in the application's third-party libraries. The scan helped me recognize how outdated dependencies could create security risks even when an application runs correctly. Secure coding is important because it protects customer information, reduces the possibility of security breaches, and helps maintain a company's reputation. For a financial company, security is especially important because customers trust the company with sensitive information.

**2. Challenges During the Assessment**

The most challenging part was understanding the vulnerability scan results and determining what they meant for the application. I was able to run Dependency-Check successfully, but I learned that identifying vulnerabilities is only one part of the process. I also need to compare the original and updated code, document specific security issues, and explain how each change addresses those issues. This is something I would focus on improving in future projects.

**3. Increasing Layers of Security**

I improved the application by implementing SHA-256 checksum generation and configuring HTTPS using a self-signed certificate created with Java Keytool. SHA-256 can help detect changes in data, while HTTPS protects information being transmitted between a browser and the server. I also used an environment variable to keep the keystore password out of the source code. In future projects, I would use OWASP guidelines, dependency scanning, and manual code reviews to help determine which vulnerabilities need to be addressed first.

**4. Testing and Verification**

After refactoring the application, I ran it in Eclipse and verified that the SHA-256 checksum was generated correctly through the HTTPS endpoint. I also performed a manual review and ran OWASP Dependency-Check to identify potential security issues in the application's dependencies. Although the application worked as expected, the scan still identified vulnerabilities in several older libraries. I learned that successful execution alone does not prove an application is secure. A more complete assessment would include comparing vulnerability results before and after refactoring and documenting how each identified issue was addressed.

**5. Resources and Tools**

The most useful tools I worked with were Eclipse, Java, Maven, Java Keytool, and OWASP Dependency-Check. I also gained experience using Java's MessageDigest class for SHA-256 hashing and configuring a Spring Boot application to use HTTPS. These are tools and practices I can use again when developing or testing software. I also learned the importance of documenting security decisions rather than relying only on screenshots and successful test results.

**6. Skills to Demonstrate to Employers**

I would use my Artemis Financial Practices for Secure Software Report to demonstrate my experience with secure software development. This project shows that I can implement hashing, configure HTTPS, generate certificates, and use vulnerability-scanning tools. I would also explain what I learned about analyzing scan results, reviewing code for security issues, and documenting the reasoning behind security improvements. These are areas I plan to continue developing as I gain more experience.

### Project Artifact

Artemis Financial Practices for Secure Software Report – Project Two

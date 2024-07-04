# **Overview:**

Our security analysis has uncovered multiple vulnerabilities in the LB-link BL-W1210M router. The identified vulnerabilities present risks of security protocol circumvention and unauthorized retrieval of sensitive data by local entities. 

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/08594bf8-5363-48f5-b74d-3c404fc75b2a)

## **Affected Version**

The router variant impacted is the LB-link BL-W1210M, with the firmware iteration V1.0.0 / Open-MATCH-V1.02 / V1.2.8.

## **Timeline**

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/9a4fefde-9078-469c-8d0b-941b34101b9c)

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/ae93abeb-4e5d-4c49-be40-e8cb023ca44c)

**1. Password Policy Bypass / Inconsistent Password Policy (CVE-2024-33373)**

**Description:**

An issue in the LB-LINK BL-W1210M v2.0 router allows attackers to bypass password complexity requirements and set single digit passwords for authentication. This vulnerability can allow attackers to access the router via a brute-force attack.

**Impact:**

The LB-LINK BL-W1210M router’s security vulnerability due to weak password protocols could lead to unauthorized access and data compromise.

**Mitigation:**

> * Enforce complex password requirements and regular password updates.

> * Integrate multi-factor authentication to add an extra level of protection.

**POC:**

The LB-link BL-W1210M router’s weak authentication, allowing Base64 credential cracking, poses a serious security risk.

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/4081f1a4-3cc7-4423-9adc-943fa18d0f66)

`Figure: Password Policy Bypass`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/a0822702-a76c-43bd-8551-7b5a773bd7c5)

`Figure: Inconsistent Password Policy`

**2. Incorrect Access Control (CVE-2024-33374)**

**Description:** 

Incorrect access control in the UART/Serial interface on the LB-LINK BL-W1210M v2.0 router allows attackers to access the root terminal without authentication

**Impact:**

The LB-LINK BL-W1210M router has a critical security flaw that could be exploited with direct access, potentially leading to data breaches. Immediate remediation is advised.

**Mitigation:**

> * Regularly update firmware to patch security flaws.

> * Restrict router access to authorized personnel only.

**POC:**

Our test device provided the following log output during boot after hitting the Enter key:

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/ca38c017-6952-44e6-b0cc-297f54ea82bb)

`Figure: Incorrect Access Control` 

**3. Credentials Stored in Cleartext / Unencrypted Credentials (CVE-2024-33375)**

**Description:** 

LB-LINK BL-W1210M v2.0 was discovered to store user credentials in plaintext within the router's firmware.

**Impact:**

The LB-LINK BL-W1210M router’s vulnerability involves storing credentials in plaintext, which may lead to unauthorized access and data risks. Urgent remediation is recommended.

**Mitigation:**

> * Ensure encryption of all sensitive data, including credentials.

> * Regularly audit and monitor access logs for unauthorized attempts.

**POC:**

LB-LINK routers’ storage of USER1 and USER2 credentials in plaintext poses a significant security threat. Immediate measures are required to prevent unauthorized access and ensure data protection.

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/aaf592fa-7932-435d-bac5-30da76396258)

`Figure: Credentials stored in Cleartext`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/0bfcd0c8-f9b9-47d5-856a-97afdbf89cff)

`Figure: Unencrypted Credentials`

**4. Clickjacking (CVE-2024-33377)**

**Description:** 

LB-LINK BL-W1210M v2.0 was discovered to contain a “clickjacking” vulnerability via the Administrator login page. Attackers can cause victim users to perform arbitrary operations via interaction with crafted elements on the web page.

**Impact:**

The LB-LINK BL-W1210M router’s vulnerability can mislead users via a transparent iframe, leading to unintended server redirection and potential security breaches.

**Mitigation:**

> * Apply anti-clickjacking measures, such as X-Frame-Options headers.

> * Educate users on safe browsing practices to prevent deceptive clicks.

**POC:**

Any unauthenticated user can load the administrator log in page in an i-frame:

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/ba6a7b4b-2df6-4c22-b5b9-3d736732ecec)

`Figure: Clickjacking`

### **The Vulnerability resides within a Third-Party Application**
 
**1. Outdated JavaScript Library** 

**Description:**  

The web app used an outdated Axios library (v0.21.0) with vulnerabilities, including Inefficient Regular Expression Complexity and Server-Side Request Forgery (SSRF) risks (CVE-2021-3749 and CVE-2020-28168).
 
`axios.min.js` 

> * **Version:** 0.21.0 

> * **Latest stable version:** 0.28.0
 
> * **Category:** Inefficient Regular Expression Complexity and Server-Side Request Forgery (SSRF)
 
> * **CVEs:** 

**CVE-2021-3749:** (Inefficient Regular Expression Complexity vulnerability) 

**CVE-2020-28168:** (Server-Side Request Forgery (SSRF) vulnerability) 

**Impact:** 

Several CVEs were found in the Outdated Axios JavaScript library used in the web application.
  
**Mitigation:** 

> * **Update Axios:** Upgrade to version 0.28.0. 

> * **Review Code:** Replace vulnerable calls with the updated version.
 
> * **Security Testing:** Verify fixes for Inefficient Regular Expression Complexity and SSRF risks. 

**POC:** 

The Axios JavaScript library version is outdated: 

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/2d4769c4-1aa2-462d-8fbc-72a7df5537cf)

`Figure: Outdated JavaScript Library - axios.min.js`

**2. HTTP-Only Flag not set on Cookies**
  
**Description:** 

The HTTP-Only Flag not being set on the “sysauth” cookie vulnerability in the LB-LINK BL W1210M router exposes users to the risk of session hijacking and unauthorized access to their accounts. The web application does not set the HTTP-only flag on “sysauth” cookie.

The HTTP Only flag is a security measure that instructs web browsers to prevent client-side scripts (e.g., JavaScript) from accessing the cookie via the “document.cookie” property. When this flag is not set, the cookie becomes vulnerable to script injection attacks, allowing malicious scripts to read and exfiltrate sensitive information stored in the cookies.

**Impact:**

LB-LINK BL-W1210M router vulnerability allows an attacker to use malicious scripts to steal the cookies which do not have HTTP-Only Flag set, compromising the confidentiality and integrity of user accounts.

**Mitigation:**

> * Set the HTTP-only flag on the “sysauth” cookie to prevent client-side script access.

> * Regularly review security policies and ensure all cookies have the flag set.

> * Conduct security testing and educate developers about secure coding practices.

**POC:**

The HTTP-Only flag is not being set on the authentication cookies in the web application after an administrator logs in:

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router-/assets/173128884/9bd96741-204c-484d-bb3d-3a96b60a54b6)

`Figure : HTTP-Only flag not set on "sysauth" Cookie` 

### **TL;DR**

> * **Security Advisory:** Multiple Vulnerabilities in LB-link BL-W1210M Router

Multiple vulnerabilities found in LB-link BL-W1210M router (firmware versions V1.0.0, Open-MATCH-V1.02, V1.2.8).

> * **Password Policy Bypass (CVE-2024-33373):** Allows single-digit passwords, risking unauthorized access. Mitigation: Enforce complex passwords and multi-factor authentication.

> * **Incorrect Access Control (CVE-2024-33374):** Access to root terminal via UART/Serial without authentication, risking data breaches. Mitigation: Regular firmware updates, restrict access.

> * **Cleartext Credentials (CVE-2024-33375):** Credentials stored in plaintext, risking unauthorized access. Mitigation: Encrypt sensitive data, audit access logs.

> * **Clickjacking (CVE-2024-33377):** Vulnerable Administrator login page, leading to potential security breaches. Mitigation: Apply anti-clickjacking measures, educate users on safe browsing.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

Join us on our journey of growth and development by signing up for our comprehensive [courses](https://academy.redfoxsec.com/).
# Cyber Security Internship: Task 3 - Local PC Vulnerability Scan

## Objective

To utilize a professional vulnerability scanning tool to identify, categorize, and remediate security weaknesses on a local personal computer.

## Methodology

1. **Tool Setup:** Registered, downloaded, and installed Tenable Nessus Essentials. Allowed the engine to fully compile its vulnerability signature plugins.

2. **Scan Configuration:** Created a "Basic Network Scan" policy targeting the local Windows 11 host (`192.xxx.xx.xxx`).

3. **Execution & Analysis:** Ran the automated scan and analyzed the resulting dashboard. Filtered findings by their Common Vulnerability Scoring System (CVSS) base scores to prioritize remediation.

4. **Reporting:** Exported the findings and generated a detailed HTML report, capturing screenshots of the most critical plugins triggered.

## Scan Summary

The Nessus scan completed in 9 minutes and identified **32 total findings**.

* **Medium Severity (3):** The scanner flagged legacy "Simple TCP/IP Services" including Echo (Port 7), Quote of the Day/QOTD (Port 17), and Chargen (Port 19). These are obsolete services that expose the machine to potential Denial of Service (DoS) and pingpong attacks.

* **Informational (29):** Standard service detections, open port logging, and banner grabs.

**Remediation:** Disable or uninstall the legacy "Simple TCPIP services" feature in the Windows registry/features menu.

## Interview Questions & Conceptual Answers

**1. What is vulnerability scanning?**
Vulnerability scanning is the automated process of proactively identifying network, application, and security misconfigurations or flaws in a system.

**2. What is the difference between vulnerability scanning and penetration testing?**
A vulnerability scan is automated and identifies *potential* weaknesses (like an unlocked door). A penetration test is a manual, authorized simulation of a cyberattack to actively *exploit* those weaknesses (testing if someone can actually walk through that door and steal data).

**3. What are some common vulnerabilities in personal computers?**
Common PC vulnerabilities include missing OS security patches, outdated third-party software (like web browsers or PDF readers), legacy services running unnecessarily (like Echo/QOTD), disabled firewalls, and weak or reused passwords.

**4. How do scanners detect vulnerabilities?**
Scanners send probes to the target system and analyze the responses (such as grabbing software banners, checking open ports, or inspecting registry keys). They then compare this gathered data against a massive database of known vulnerability signatures or "plugins."

**5. What is CVSS?**
CVSS stands for the Common Vulnerability Scoring System. It is a standardized framework used worldwide to assess and rate the severity of a security vulnerability on a scale from 0.0 to 10.0 (Info, Low, Medium, High, Critical).

**6. How often should vulnerability scans be performed?**
Scans should be performed continuously or on a regular schedule (e.g., weekly or monthly) and immediately after any significant changes to the network architecture or system updates.

**7. What is a false positive in vulnerability scanning?**
A false positive occurs when the scanning tool incorrectly flags a secure system or configuration as vulnerable. This often requires manual verification by a security analyst to confirm the risk doesn't actually exist.

**8. How do you prioritize vulnerabilities?**
Vulnerabilities are prioritized by combining the CVSS base score (handling Critical and High severities first), the exploitability of the flaw (whether active exploit code exists in the wild), and the criticality of the affected asset to the business operations.

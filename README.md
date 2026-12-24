# Static Application Security Testing (SAST) Using SonarQube and Docker

## 1. Project Overview

This project demonstrates how to perform **Static Application Security Testing (SAST)** on a sample web application containing HTML and JavaScript source code using SonarQube and Docker.

The objective is to configure SonarQube Scanner, connect it to a SonarQube server, analyze application source code, identify code quality and security-related issues, and review the analysis results through the SonarQube dashboard.

### 1. SonarQube Project Health Dashboard

![SonarQube Project Health Dashboard](./images/Screenshot%202026-12-24%20103411.png)

### 2. SonarQube SAST Analysis Results


![SonarQube SAST Analysis Results](./images/Screenshot%202026-12-24%20103430.png)


### Objectives

- Configure a local SAST testing environment.
- Connect SonarScanner to a SonarQube server.
- Analyze HTML and JavaScript source code.
- Identify potential vulnerabilities and coding issues.
- Review reliability, security, and maintainability metrics.
- Understand SonarQube Quality Gate results.
- Document findings and remediation activities.

## 2. Tools and Technologies

| Tool | Purpose |
|---|---|
| SonarQube | Static application security and code quality analysis |
| SonarScanner CLI | Analyzes source code and submits reports |
| Docker | Runs SonarScanner in an isolated container |
| PowerShell | Executes configuration and scanning commands |
| HTML | Sample frontend source code |
| JavaScript | Sample application logic |
| Windows | Local testing environment |

## 3. Project Architecture

The scanning workflow:

```text
          Local Windows Machine
                   |
                   |
          SecurityTest Project
                   |
          +--------+--------+
          |                 |
       index.html         app.js
          |                 |
          +--------+--------+
                   |
          sonar-project.properties
                   |
                   |
              Docker
                   |
            SonarScanner CLI
                   |
             Authentication
              using Token
                   |
                   |
          SonarQube Server
                   |
             Source Analysis
                   |
                   |
          SonarQube Dashboard
                   |
          +--------+---------+
          |                  |
      Code Issues        Quality Gate
          |                  |
          +--------+---------+
                   |
             Scan Results
```

## 4. Project Directory Structure

Created a project directory named `SecurityTest`.

```text
SecurityTest/
│
├── app.js
├── index.html
└── sonar-project.properties
```

### File descriptions

**app.js**

Contains the JavaScript application logic, including sample functions, user input handling, and DOM manipulation.

**index.html**

Contains the HTML structure of the sample web application, including the username input field and output section.

**sonar-project.properties**

Contains the project configuration required by SonarScanner.

## 5. Step 1 – Verify SonarQube Server

Opened the SonarQube dashboard through the browser.

Server URL:

```text
http://<SONARQUBE_SERVER>:9000
```

Logged into the SonarQube dashboard and verified that the server was accessible.

## 6. Step 2 – Create a SonarQube Project

Created a project in SonarQube with the following details:

| Configuration | Value |
|---|---|
| Project Name | Security Test1 |
| Project Key | Security-Test1 |
| Project Version | 1.0 |
| Source Type | HTML and JavaScript |

The project key uniquely identifies the project during scanning.

## 7. Step 3 – Configure SonarQube Project Properties

Created a file named:

```text
sonar-project.properties
```

Added the following configuration:

```properties
sonar.projectKey=Security-Test1
sonar.projectName=Security Test1
sonar.projectVersion=1.0
sonar.sources=.
sonar.sourceEncoding=UTF-8
```

### Configuration explanation

| Property | Description |
|---|---|
| sonar.projectKey | Unique project identifier |
| sonar.projectName | Project display name |
| sonar.projectVersion | Application version |
| sonar.sources | Specifies the source directory |
| sonar.sourceEncoding | Specifies UTF-8 encoding |

The `sonar.sources=.` property tells SonarScanner to analyze the configured source files in the project directory.

## 8. Step 4 – Configure Authentication

SonarQube requires authentication before accepting analysis reports.

Generated a **Project Analysis Token** from:

```text
SonarQube → My Account → Security
```

Selected the project `Security-Test1` and generated an analysis token.

### Load the token into PowerShell

Used a secure prompt to avoid displaying the token in the terminal.

```powershell
$secure = Read-Host "Enter SonarQube token" -AsSecureString

$env:SONAR_TOKEN = [System.Net.NetworkCredential]::new("", $secure).Password
```

Verified that the token was loaded:

```powershell
"Token loaded: $([bool]$env:SONAR_TOKEN)"
```

Expected output:

```text
Token loaded: True
```

Checked the token length without displaying its value:

```powershell
$env:SONAR_TOKEN.Length
```

**Security note:** Never upload authentication tokens to GitHub or include them in screenshots, source code, or documentation.

## 9. Step 5 – Validate SonarQube Authentication

Before executing the scan, verified whether the SonarQube server accepted the generated token.

Executed:

```powershell
docker run --rm `
-e "SONAR_TOKEN=$env:SONAR_TOKEN" `
curlimages/curl:latest `
-sS -u "$($env:SONAR_TOKEN):" `
http://<SONARQUBE_SERVER>:9000/api/authentication/validate
```

Expected successful response:

```json
{
  "valid": true
}
```

This confirmed that the authentication token was valid.

### Authentication troubleshooting

Initially, authentication returned:

```json
{
  "valid": false
}
```

The issue was resolved by generating a new Project Analysis Token, loading the complete token into the PowerShell environment variable, and validating it again.

## 10. Step 6 – Navigate to the Project Directory

Opened PowerShell and navigated to the project directory.

```powershell
cd "C:\Users\<USERNAME>\Desktop\SecurityTest"
```

Verified the project files:

```powershell
dir -Name
```

Expected output:

```text
app.js
index.html
sonar-project.properties
```

This confirmed that the source files and SonarQube configuration were available.

## 11. Step 7 – Execute SonarQube Scanner Using Docker

Executed the following command to start the SAST analysis:

```powershell
docker run --rm `
-e "SONAR_HOST_URL=http://<SONARQUBE_SERVER>:9000" `
-e "SONAR_TOKEN=$env:SONAR_TOKEN" `
-v "${PWD}:/usr/src" `
sonarsource/sonar-scanner-cli
```

### Explanation of the command

| Parameter | Description |
|---|---|
| docker run | Starts a Docker container |
| --rm | Removes the temporary container after execution |
| SONAR_HOST_URL | Specifies the SonarQube server URL |
| SONAR_TOKEN | Passes the authentication token securely through an environment variable |
| -v | Mounts the local project directory into the container |
| ${PWD} | Represents the current PowerShell directory |
| /usr/src | Scanner's project directory inside the container |
| sonarsource/sonar-scanner-cli | SonarScanner Docker image |

### What happened during scanning?

1. Docker started the SonarScanner CLI container.
2. The local project directory was mounted into the container.
3. SonarScanner read `sonar-project.properties`.
4. The configured source files were analyzed using the applicable language analyzers and rules.
5. The analysis report was submitted to the SonarQube server.
6. SonarQube processed the analysis and updated the project dashboard.
7. The Quality Gate status and analysis metrics became available.

## 12. Step 8 – Verify Scan Execution

After executing the scanner, the terminal returned:

```text
INFO Analysis total time: 41.138 s
INFO SonarScanner Engine completed successfully
INFO EXECUTION SUCCESS
INFO Total time: 54.066s
```

### Execution result

**Status: SUCCESS**

This confirms that SonarScanner completed the analysis and successfully submitted the report to SonarQube.

## 13. Step 9 – Review SonarQube Dashboard

Opened the SonarQube dashboard and navigated to:

```text
Projects → Security Test1 → Overview
```

Reviewed the following metrics:

- Quality Gate status
- Security issues
- Reliability issues
- Maintainability issues
- Code duplication
- Code coverage
- Security hotspots

### Initial Scan Results

| Metric | Result |
|---|---:|
| Quality Gate | Passed |
| Total Issues | 2 |
| Security Issues | 0 |
| Reliability Issues | 2 |
| Maintainability Issues | 0 |
| Code Duplication | 0.0% |
| Code Coverage | 0.0% |

### Reliability Issues Identified

SonarQube identified the following two issues:

**Finding 1: Input elements should be labeled**

Rule:

```text
"input", "select" and "textarea" tags should be labeled
```

Issue count: 1

Description:

Input elements should have associated labels to improve accessibility and usability.

Recommended remediation:

```html
<label for="username">Username</label>
<input type="text" id="username">
```

**Finding 2: HTML or BODY element should have a language attribute**

Rule:

```text
"<html>" or "<body>" element should have a language attribute
```

Issue count: 1

Description:

The HTML document should declare its primary language.

Recommended remediation:

```html
<html lang="en">
```

These findings were categorized as reliability issues in the reported dashboard.

## 14. Understanding the Quality Gate

The initial scan returned:

```text
Quality Gate: PASSED
All conditions passed
```

A Quality Gate evaluates the analysis results against configured quality conditions.

A passed Quality Gate does not mean the application is completely secure or free from vulnerabilities.

The dashboard reported zero security issues, while two reliability issues were identified.

Further security testing and manual review are necessary before making any security assurance claims.

## 15. Troubleshooting Performed

| Problem | Cause | Resolution |
|---|---|---|
| HTTP 401 Unauthorized | Invalid or missing token | Generated a replacement token |
| Authentication returned false | Incorrect token value loaded | Loaded the complete token and validated again |
| Token not loaded | PowerShell environment variable was empty | Configured `$env:SONAR_TOKEN` |
| PowerShell configuration errors | Properties entered directly into terminal | Added properties to `sonar-project.properties` |

## 16. Key Learnings

Through this hands-on exercise, I learned:

- How to configure a SonarQube project.
- How to create and use Project Analysis Tokens.
- How to validate SonarQube authentication through its API.
- How to run SonarScanner using Docker.
- How Docker volume mounting provides access to local source code.
- How SonarQube analyzes source code and reports findings.
- How to interpret Security, Reliability, and Maintainability metrics.
- How to understand Quality Gate results.
- How to troubleshoot authentication and scanner execution issues.

## 17. Next Steps

The following activities are planned to extend the assessment:

- [ ] Remediate the two identified reliability issues.
- [ ] Execute another SonarQube scan.
- [ ] Compare initial and subsequent scan results.
- [ ] Review Security Hotspots and manually assess their validity.
- [ ] Introduce controlled security test cases.
- [ ] Validate detection of known insecure coding patterns.
- [ ] Integrate SonarQube scanning into a Jenkins CI/CD pipeline.
- [ ] Prepare a final SAST assessment report.

## 18. Conclusion

Successfully configured and executed a SonarQube-based SAST assessment against a sample HTML and JavaScript web application using Docker.

The scanner completed successfully, and the analysis results were published to the SonarQube dashboard.

The initial assessment reported two reliability issues, zero security issues, zero maintainability issues, and a passed Quality Gate.

This exercise established a practical foundation for source-code security analysis and future DevSecOps integration.


## 19. Scan Evidence – SonarQube Dashboard

### Screenshot 1 – Project Health Dashboard

This screenshot shows the SonarQube project overview, Quality Gate status, and analysis metrics.

![SonarQube Project Health Dashboard](screenshots/Screenshot%202026-12-24%20103411.png)

### Screenshot 2 – SAST Analysis Results

This screenshot shows the findings identified during the initial source-code analysis.

![SonarQube SAST Analysis Results](screenshots/Screenshot%202026-12-24%20103430.png)


---

**Project:** HTML & JavaScript SAST Assessment  
**Platform:** SonarQube  
**Execution:** Docker + SonarScanner CLI  
**Assessment Type:** Static Application Security Testing (SAST)  
**Result:** Successful Initial Scan

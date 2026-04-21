# Cross Site Scripting (XSS) – DVWA Project

This project demonstrates a Cross Site Scripting (XSS) vulnerability using DVWA (Damn Vulnerable Web Application).

## 📌 Objective
To identify and exploit XSS vulnerability and understand its impact.

## 🛠 Tools Used
- DVWA
- XAMPP
- Browser (Chrome)

## ⚙️ Environment
- Localhost setup using XAMPP
- DVWA Security Level: LOW

## 💥 Payload Used
<script>alert('XSS')</script>

## 🚀 Steps to Reproduce
1. Open DVWA
2. Navigate to XSS (Reflected)
3. Enter payload in input field
4. Click Submit

## 📸 Proof of Concept
- Alert popup triggered successfully
- JavaScript executed in browser

(Add screenshots in /screenshots folder)

## ⚠️ Impact
- Execution of malicious scripts
- Cookie/session theft
- Phishing attacks
- Account hijacking

## 🛡 Mitigation
- Input validation
- Output encoding
- Content Security Policy (CSP)

## 📂 Project Structure

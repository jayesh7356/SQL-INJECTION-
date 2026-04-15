# 🔐 SQL Injection Attack on DVWA (Low Security)

---

## 📖 Overview

This project demonstrates a basic SQL Injection attack on a vulnerable web application (DVWA) running at low security level.

---

## 🎯 Objective

* Understand SQL Injection vulnerability
* Exploit input fields to manipulate database queries
* Extract sensitive data from the database

---

## 🛠️ Tools Used

* **DVWA (Damn Vulnerable Web Application)**
* **Kali Linux**
* **Web Browser**

---

## ⚙️ Methodology

### 1. Setup DVWA

DVWA was installed on a local server and accessed via browser.

---

### 2. Set Security Level

Security level was set to **Low** to allow exploitation.

---

### 3. Perform SQL Injection

Input used:

```bash
' OR '1'='1
```

---

### 4. Result

The application returned all user records from the database.

---

## 🔍 Explanation of Vulnerability

The application fails to sanitize user input.

Original query:

```sql
SELECT * FROM users WHERE id = '1';
```

Injected query:

```sql
SELECT * FROM users WHERE id = '' OR '1'='1';
```

👉 Since condition is always TRUE, all records are returned.

---

## ⚠️ Security Impact

* Unauthorized access to database
* Exposure of sensitive data
* Authentication bypass

---

## 🛡️ Prevention Measures

* Use prepared statements (parameterized queries)
* Validate and sanitize input
* Use ORM frameworks
* Implement Web Application Firewall (WAF)

---

## 📁 Files Included

* `sql_injection_exploit.sh` → Exploit description
* `sqli_result.png` → Screenshot of attack

---

## ✅ Conclusion

SQL Injection is a critical vulnerability that allows attackers to manipulate database queries. Proper input validation and secure coding practices are essential to prevent such attacks.

---

## ⚠️ Disclaimer

This experiment was conducted in a controlled environment (DVWA) for educational purposes only.

---

## 👨‍💻 Author

**JAYESH PATIL**
Cybersecurity Enthusiast | Ethical Hacking Learner

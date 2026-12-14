# SQL Injection (SQLi) – Study & Revision Notes

## 1. What is SQL Injection?

SQL Injection (SQLi) is a web security vulnerability that allows attackers to manipulate SQL queries through untrusted user input and potentially gain unauthorized access to a database.

**Impacts:**
- Access sensitive or unauthorized data.
- Modify or delete database records.
- Bypass authentication.
- Access other users' information.
- In some cases, compromise the underlying server.

## 2. SQL Injection Vulnerability Detection

SQLi can be detected manually or automatically.

**Manual Testing Methods:**

1. **Single Quote (`'`):** Check for SQL errors or unusual responses.
2. **SQL Syntax:** Use SQL-specific syntax and compare responses.
3. **Boolean-Based:** Test TRUE and FALSE conditions.
4. **Error-Based:** Trigger database errors to reveal information.
5. **Time-Based:** Use time-delay functions and observe response time.
6. **OAST:** Monitor external DNS or HTTP interactions.

**Automated Detection:**
- Burp Suite Scanner
- SQLmap

## 3. Common SQL Injection Types

### A. Retrieving Hidden Data
Modify a SQL query to retrieve hidden or additional records.

Example:
```sql
' OR 1=1--
```

### B. Authentication Bypass
Manipulate login queries to bypass password verification.

Example:
```sql
administrator'--
```

### C. UNION-Based SQL Injection
Use the `UNION` operator to retrieve data from other database tables.

**Important Steps:**
1. Determine the number of columns using `ORDER BY` or `UNION SELECT NULL`.
2. Identify columns that accept text.
3. Retrieve data from other tables.

Example:
```sql
' UNION SELECT username, password FROM users--
```

**Important Rules:**
- Both SELECT statements must return the same number of columns.
- Corresponding columns must have compatible data types.

### D. Error-Based SQL Injection
Use database errors to extract information.

Example (Oracle):
```sql
' || (SELECT CASE WHEN (1=1)
THEN TO_CHAR(1/0) ELSE NULL END FROM dual)--
```

- A database error reveals that the condition is TRUE.
- No error indicates that the condition is FALSE.

### E. Boolean-Based Blind SQL Injection
Extract information by comparing application responses for TRUE and FALSE conditions.

Example:
```sql
' AND '1'='1
```
TRUE condition.

```sql
' AND '1'='2
```
FALSE condition.

**Password Extraction Functions:**
```sql
LENGTH(password)
SUBSTRING(password,1,1)
```

### F. Time-Based Blind SQL Injection
Use database delay functions to identify TRUE and FALSE conditions.

**Common Functions:**

| Database | Delay Function |
|---|---|
| MySQL | `SLEEP(5)` |
| PostgreSQL | `pg_sleep(5)` |
| Oracle | `DBMS_PIPE.RECEIVE_MESSAGE()` |

Example (PostgreSQL):
```sql
'||(SELECT pg_sleep(5))--
```

A noticeable response delay indicates successful execution of the delay expression.

### G. Out-of-Band (OAST) SQL Injection
OAST uses an external server to detect or extract information when the application does not show query results.

**Process:**
1. Generate a unique Burp Collaborator domain.
2. Inject a payload that triggers an external DNS or HTTP request.
3. Poll Collaborator for interactions.
4. Observe the interaction to confirm the vulnerability.
5. In some cases, data can be included in the external request.

**Important:** OAST can work even when SQL queries execute asynchronously.

### H. XML-Based SQL Injection and WAF Bypass
SQL Injection can occur when XML input is used in database queries.

**Important Concepts:**
- XML injection point: `storeId`
- UNION-based SQLi
- XML entity encoding
- WAF bypass using Hackvertor

**Hackvertor:** A Burp Suite extension used to encode or transform payloads, including `hex_entities` and `dec_entities`.

## 4. SQL Injection in Different Query Parts

SQLi can occur in different parts of SQL statements.

1. **SELECT:** Within selected values or query conditions.
2. **INSERT:** Within inserted values.
3. **UPDATE:** Within updated values or the `WHERE` clause.
4. **ORDER BY:** Within sorting conditions.
5. **Table/Column Names:** Where dynamically constructed SQL identifiers are used.

## 5. Important SQL Functions and Operators

| Function / Operator | Purpose |
|---|---|
| `UNION` | Combine results of SELECT queries |
| `ORDER BY` | Sort query results |
| `NULL` | Represent missing/unknown values |
| `LENGTH()` | Find string length |
| `SUBSTRING()` | Extract part of a string |
| `SUBSTR()` | Extract part of a string |
| `CONCAT()` | Join strings |
| `||` | String concatenation in Oracle/PostgreSQL |
| `--` | SQL single-line comment |
| `#` | MySQL single-line comment |
| `CASE WHEN` | Conditional SQL expression |
| `DUAL` | Oracle's special one-row table |

## 6. Database Identification

Different databases use different functions and syntax.

| Database | Version Query | Important Feature |
|---|---|---|
| MySQL | `SELECT @@version` | `#` comment |
| PostgreSQL | `SELECT version()` | `pg_sleep()` |
| Oracle | `SELECT * FROM v$version` | `DUAL` |

## 7. SQL Injection Testing Tools

- **Burp Suite:** Intercept and modify HTTP requests.
- **Repeater:** Manually test SQL injection payloads.
- **Intruder:** Automate payload testing.
- **Decoder:** Encode and decode payloads.
- **Hackvertor:** Transform payloads, including XML entity encoding.
- **Collaborator:** Detect external DNS and HTTP interactions.
- **SQLmap:** Automate SQL injection detection and exploitation.

## 8. SQL Injection Prevention

1. **Prepared Statements:** Use parameterized queries.
2. **Input Validation:** Validate user input.
3. **Least Privilege:** Give database accounts only necessary permissions.
4. **Safe Error Handling:** Avoid exposing database errors.
5. **Allowlist Validation:** Restrict input to expected values.
6. **Avoid Dynamic SQL:** Do not build SQL queries through unsafe string concatenation.
7. **WAF:** Use as an additional security layer, not as a replacement for secure coding.

## 9. Important Terms for Revision

| Term | Short Meaning |
|---|---|
| SQLi | SQL Injection |
| Blind SQLi | SQL results are not directly visible |
| UNION Attack | Retrieve data from another query |
| OAST | Detect vulnerabilities through external interactions |
| WAF | Web Application Firewall |
| XXE | XML External Entity |
| Payload | Input designed to test or exploit a vulnerability |
| Burp Repeater | Manually resend and modify requests |
| Burp Intruder | Automate request payload testing |
| Collaborator | Detect external interactions |
| PoC | Proof of Concept |

## 10. Quick Revision – Remember These

- **UNION SQLi:** Find column count and compatible data types.
- **Boolean-Based:** Compare TRUE and FALSE responses.
- **Error-Based:** Use database errors to reveal information.
- **Time-Based:** Detect SQLi through response delays.
- **OAST:** Detect or extract data through external interactions.
- **XML SQLi:** Inject SQL through XML input.
- **WAF Bypass:** Test alternative encodings when filters block input.
- **Prevention:** Prepared statements are the primary defense.

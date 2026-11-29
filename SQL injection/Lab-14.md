[Lab: Blind SQL injection with time delays](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)  


## Steps to Solve

### 1. Identify SQL Injection
- Open the lab and intercept the request using Burp Suite.
- Locate the `TrackingId` cookie.
- Send the request to Burp Repeater.

### 2. Test Database-Specific Sleep Functions

Test different database sleep functions to identify the database type.

**MySQL:**
```sql
'|| (SELECT SLEEP(10)) ||'
```
No delay observed.

**Oracle:**
```sql
'|| (dbms_pipe.receive_message(('a'),10)) ||'
```
No delay observed.

**PostgreSQL:**
```sql
'|| (SELECT pg_sleep(10)) ||'
```
A 10-second delay occurs, indicating PostgreSQL.

### 3. Confirm the Vulnerability

Use the successful payload in the `TrackingId` cookie:

```sql
'|| (SELECT pg_sleep(10)) ||'
```

The application takes approximately 10 seconds to respond, confirming the time-based SQL injection.

## Key Takeaways
- Time-Based Blind SQL Injection
- Database identification through sleep functions
- PostgreSQL `pg_sleep()` function
- Cookie manipulation using Burp Suite

## Lab Information
- **Vulnerability:** Blind SQL Injection
- **Attack Type:** Time-Based
- **Database:** PostgreSQL
- **Injection Point:** TrackingId Cookie
- **Tools:** Burp Suite (Proxy and Repeater)

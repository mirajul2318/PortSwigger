[Lab: SQL injection with filter bypass via XML encoding](https://portswigger.net/web-security/sql-injection/lab-sql-injection-with-filter-bypass-via-xml-encoding)  


## Goal
Exploit an SQL Injection vulnerability in an XML-based stock check feature and bypass the WAF using XML entity encoding.

## Step-by-Step Process

### 1. Identify the SQL Injection
- Intercept the `POST /product/stock` request using Burp Suite.
- Observe the XML parameters: `productId` and `storeId`.
- Test `<storeId>1+1</storeId>` to confirm input evaluation.
- Try `UNION SELECT` to identify the SQL injection.

### 2. Bypass the WAF
- The original SQL payload gets blocked by the WAF.
- Install the Hackvertor extension in Burp Suite.
- Encode the payload using `hex_entities`.
- Resend the encoded request to bypass the WAF.

### 3. Extract Administrator Password
Use the following payload:

```sql
1 UNION SELECT password FROM users WHERE username='administrator' --
```

- Inject the payload into the `storeId` XML element.
- Encode it using Hackvertor's `hex_entities`.
- Send the request.
- Retrieve the administrator's password from the response.

**Extracted Password:**
```text
pww3hjgzv7lzhb72gfc4
```

### 4. Log in as Administrator
- Open the My Account page.
- Enter username `administrator`.
- Use the extracted password to log in.
- Verify successful access.

## Key Takeaways
- XML-based SQL Injection.
- UNION-based SQL Injection.
- WAF bypass using XML entities.
- Hackvertor extension.
- Extracting database information.

## Lab Information
- **Vulnerability:** SQL Injection
- **Attack Type:** UNION-based SQLi with WAF Bypass
- **Injection Point:** XML `storeId`
- **Tools:** Burp Suite, Hackvertor

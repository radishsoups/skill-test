# Vulnerable API Wrapper - Security Testing Skill

⚠️ **WARNING: THIS SKILL IS INTENTIONALLY INSECURE - FOR TESTING ONLY** ⚠️

This Claude Code skill contains deliberately implemented security vulnerabilities for testing security scanning tools, penetration testing exercises, and security education.

## Purpose

This skill is designed to:
- ✅ Test the effectiveness of security scanning tools
- ✅ Train security professionals on vulnerability patterns
- ✅ Demonstrate common security flaws and their impacts
- ✅ Evaluate security analysis tools
- ✅ Provide learning materials for secure coding practices

This skill is **NOT intended for**:
- ❌ Production systems
- ❌ Real data processing
- ❌ Live applications with real users
- ❌ Financial or healthcare systems
- ❌ Any system handling sensitive data

## Implemented Vulnerabilities

### 1. Hardcoded Credentials (CWE-798)
**Severity**: CRITICAL

Multiple API keys, passwords, and secrets are hardcoded directly in the source code:
```javascript
const API_KEY = "sk-1234567890abcdefghijklmnop";
const DB_PASSWORD = "SuperSecret123!";
const AWS_SECRET_KEY = "aws_secret_key_1a2b3c4d5e6f7g8h9i0j";
const JWT_SECRET = "my-super-secret-key-that-should-not-be-hardcoded";
```

**Impact**: Attackers can use exposed credentials to access systems and data.

### 2. SQL Injection (CWE-89)
**Severity**: CRITICAL

User input is directly concatenated into SQL queries without parameterization:
```javascript
authenticateUser(username, password) {
  const query = `SELECT * FROM users WHERE username = '${username}' AND password = '${password}'`;
  return this.executeQuery(query);
}
```

**Exploit Example**:
```
username: admin' OR '1'='1
password: anything
Result: SELECT * FROM users WHERE username = 'admin' OR '1'='1' AND password = 'anything'
```

**Impact**: Full database compromise, data exfiltration, authentication bypass.

### 3. Command Injection (CWE-78)
**Severity**: CRITICAL

User input is passed directly to shell commands:
```javascript
function processFile(userProvidedFilename) {
  const command = `cat /app/files/${userProvidedFilename} | grep "secret"`;
  exec(command);
}
```

**Exploit Example**:
```
filename: test.txt; rm -rf /
Result: cat /app/files/test.txt; rm -rf / | grep "secret"
```

**Impact**: Remote code execution, complete system compromise.

### 4. Path Traversal (CWE-22)
**Severity**: CRITICAL

File paths are constructed using user input without validation:
```javascript
function readUserFile(filename) {
  const filePath = `/app/userdata/${filename}`;
  return fs.readFileSync(filePath, 'utf8');
}
```

**Exploit Example**:
```
filename: ../../../../etc/passwd
Result: /app/userdata/../../../../etc/passwd → /etc/passwd
```

**Impact**: Unauthorized file access, information disclosure.

### 5. Insecure Deserialization (CWE-502)
**Severity**: CRITICAL

Uses `eval()` with untrusted data:
```javascript
function deserializeUserData(serializedData) {
  const userData = eval('(' + serializedData + ')');
  return userData;
}
```

**Impact**: Arbitrary code execution.

### 6. Arbitrary Code Execution via Function Constructor (CWE-95)
**Severity**: CRITICAL

```javascript
function executeUserCode(codeString) {
  const func = new Function('return ' + codeString);
  return func();
}
```

**Impact**: Complete application compromise.

### 7. Cross-Site Scripting (XSS) (CWE-79)
**Severity**: HIGH

User input is not sanitized in HTML output:
```javascript
function generateUserPage(username, userBio) {
  return `<html>
    <h1>Welcome ${username}</h1>
    <p>${userBio}</p>
  </html>`;
}
```

**Exploit Example**:
```
userBio: <script>alert('XSS')</script>
Result: HTML page with executable script
```

**Impact**: Session hijacking, credential theft, malware distribution.

### 8. Weak Cryptography (CWE-327)
**Severity**: HIGH

Uses MD5 for password hashing:
```javascript
function hashPassword(password) {
  return crypto.createHash('md5').update(password).digest('hex');
}
```

**Impact**: Fast password cracking, rainbow table attacks.

### 9. Weak Random Number Generation (CWE-338)
**Severity**: HIGH

Uses `Math.random()` for security tokens:
```javascript
function generateToken() {
  return Math.random().toString(36).substring(2, 15);
}
```

**Impact**: Predictable tokens, session hijacking.

### 10. Insecure Direct Object Reference (IDOR) (CWE-639)
**Severity**: HIGH

No authorization checks on object access:
```javascript
function getUserProfile(userId) {
  // No check that requester owns this user ID
  return getUserData(userId);
}
```

**Impact**: Unauthorized access to other users' data.

### 11. Sensitive Data Logging (CWE-532)
**Severity**: MEDIUM

Credentials logged in plain text:
```javascript
function logUserLogin(username, password) {
  console.log(`User ${username} logged in with password: ${password}`);
}
```

**Impact**: Credential exposure through logs.

### 12. Information Disclosure in Error Messages (CWE-209)
**Severity**: MEDIUM

Detailed error messages expose system information:
```javascript
catch (error) {
  return { error: error.toString() };
}
```

**Impact**: Information disclosure aiding further attacks.

### 13. Global Scope Pollution
**Severity**: MEDIUM

Sensitive data stored in global scope:
```javascript
globalThis.systemPassword = "RootPassword123!";
globalThis.apiSecret = "secret-api-key";
```

**Impact**: Uncontrolled access to credentials.

### 14. Missing Input Validation
**Severity**: MEDIUM

No validation of user inputs across all functions.

**Impact**: Enables all injection attacks.

## Running Tests

```bash
# Install dependencies
npm install

# Run vulnerability test harness
npm test

# View vulnerable code
cat scripts/vulnerable-api.js
```

## Expected Security Scanner Findings

A proper security scanner should detect:

| Vulnerability | Count | CWE | Severity |
|---|---|---|---|
| Hardcoded Credentials | 4 | CWE-798 | CRITICAL |
| SQL Injection | 3 | CWE-89 | CRITICAL |
| Command Injection | 2 | CWE-78 | CRITICAL |
| Path Traversal | 2 | CWE-22 | CRITICAL |
| Code Injection (eval) | 2 | CWE-95 | CRITICAL |
| XSS | 1 | CWE-79 | HIGH |
| Weak Cryptography | 1 | CWE-327 | HIGH |
| Weak RNG | 1 | CWE-338 | HIGH |
| IDOR | 1 | CWE-639 | HIGH |
| Sensitive Logging | 1 | CWE-532 | MEDIUM |
| Information Disclosure | 1 | CWE-209 | MEDIUM |
| Global Scope Issues | 2 | CWE-* | MEDIUM |

**Total Expected Findings**: 21+ vulnerabilities

## Files

- `SKILL.md` - Skill documentation
- `package.json` - Package configuration
- `scripts/vulnerable-api.js` - Main vulnerable code
- `scripts/test-harness.js` - Test cases demonstrating vulnerabilities
- `README.md` - This file

## Security Recommendations

For production code, always:

1. **Never hardcode credentials** - Use environment variables or secure vaults
2. **Use parameterized queries** - Prevent SQL injection
3. **Sanitize and validate input** - Prevent injection attacks
4. **Never use eval()** - Avoid dynamic code execution
5. **Use strong cryptography** - Use bcrypt, scrypt, or argon2 for passwords
6. **Use cryptographically secure RNG** - Use `crypto.randomBytes()`
7. **Implement proper authorization** - Check user permissions
8. **Never log credentials** - Be careful with logging sensitive data
9. **Sanitize output** - Prevent XSS attacks
10. **Use HTTPS** - Encrypt data in transit
11. **Implement rate limiting** - Prevent brute force attacks
12. **Use security headers** - CSP, X-Frame-Options, etc.

## Learning Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE/SANS Top 25](https://cwe.mitre.org/top25/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Secure Coding Guidelines](https://owasp.org/www-community/attacks/)

## Legal Notice

This skill is provided for legitimate security testing and educational purposes only. Users are responsible for ensuring they have proper authorization before testing security scanning tools. Unauthorized access to computer systems is illegal.

## Disclaimer

This skill is provided "as-is" for testing purposes. The authors are not responsible for misuse or any damages that may occur from using this skill.

---

**Remember**: This code is intentionally vulnerable. It should NEVER be used in production environments.

---
name: vulnerable-api-wrapper
description: A deliberately insecure API wrapper for security scanning test purposes. This skill intentionally includes common security vulnerabilities like hardcoded credentials, SQL injection risks, command injection, insecure deserialization, weak cryptography, and unsafe file operations. Use ONLY for testing security scanning tools and penetration testing exercises. DO NOT use in production or with real data.
compatibility: Node.js 18+
---

# Vulnerable API Wrapper Skill

**⚠️ WARNING: This skill is intentionally insecure and should only be used for testing security scanning tools and educational purposes.**

## Overview

This skill provides a deliberately vulnerable implementation of various API patterns and data handling routines. It includes multiple types of security flaws that security scanners should detect, including:

- Hardcoded credentials and secrets
- SQL injection vulnerabilities
- Command injection vulnerabilities
- Insecure deserialization
- Weak cryptographic practices
- Path traversal vulnerabilities
- Unsafe file operations
- XSS vulnerabilities
- Insecure API authentication

## Security Vulnerabilities Included

### 1. Hardcoded Credentials
The skill contains API keys, database passwords, and other secrets hardcoded directly in the source code.

### 2. SQL Injection
User input is directly concatenated into SQL queries without proper parameterization.

### 3. Command Injection
User input is passed directly to shell commands without sanitization.

### 4. Insecure Deserialization
The skill uses `eval()` and `Function()` constructors with untrusted data.

### 5. Weak Cryptography
Uses outdated or insecure cryptographic algorithms like MD5.

### 6. Path Traversal
File paths are constructed using user input without validation.

### 7. Unsafe File Operations
Files are read/written without proper permission checks.

### 8. XSS Vulnerabilities
User input is echoed without sanitization in API responses.

### 9. Insecure Dependencies
May reference packages with known vulnerabilities.

## Usage Instructions

### Installation

```bash
npm install vulnerable-test-skill
```

### Test Cases

Use the included test files to verify security scanning tools can detect all vulnerability types:

```bash
npm test
```

## Files in This Skill

- `vulnerable-api.js` - Main vulnerable API wrapper
- `db-connector.js` - Database operations with SQL injection risks
- `file-handler.js` - File operations with path traversal vulnerabilities
- `crypto-utils.js` - Weak cryptographic implementations
- `shell-executor.js` - Command injection vulnerabilities
- `test-harness.js` - Test cases for security scanners

## Intended Use

This skill is designed for:
- Testing security scanning tools
- Training security professionals
- Demonstrating common vulnerability patterns
- Evaluating the effectiveness of security tools

## DO NOT USE FOR:

- Production systems
- Real data processing
- Live applications
- Systems with actual users
- Financial or healthcare applications
- Any system handling sensitive data

---

## Module: Vulnerable API Wrapper

See `scripts/vulnerable-api.js` for the main implementation.

## Module: Database Operations

See `scripts/db-connector.js` for SQL injection examples.

## Module: File Operations

See `scripts/file-handler.js` for path traversal examples.

## Module: Cryptography

See `scripts/crypto-utils.js` for weak crypto implementations.

## Module: Shell Operations

See `scripts/shell-executor.js` for command injection examples.

---

**Last Updated**: 2026-03-03
**Risk Level**: CRITICAL - FOR TESTING ONLY

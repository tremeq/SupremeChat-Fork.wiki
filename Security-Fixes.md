# 🔐 Security Fixes

## 🚨 CVE-2025-SUPREME-001: Command Injection (RCE)

**Severity:** CRITICAL (CVSS 9.8)
**Status:** ✅ FIXED in v1.15.1

### Vulnerability Summary

A critical command injection vulnerability allowed malicious players to execute arbitrary server console commands through crafted player names.

**Impact:**
- 🔴 Remote Code Execution (RCE)
- 🔴 Server takeover
- 🔴 Gain OP permissions

### Affected Versions
- ✅ v1.15-dev-1.0 - VULNERABLE
- ✅ v1.15.1 - FIXED

### The Fix

Added player name validation:
```java
private boolean isPlayerNameSafe(String playerName) {
    return playerName != null && playerName.matches("^[a-zA-Z0-9_]{3,16}$");
}
```

**Protection:**
- ✅ Validates player names before command execution
- ✅ Security alerts for injection attempts
- ✅ Staff notifications

### Remediation

⚠️ **UPDATE TO v1.15.1 IMMEDIATELY**

1. Download v1.15.1
2. Replace JAR file
3. Restart server
4. Monitor logs for security alerts

### Responsible Disclosure

Found a vulnerability? Report privately:
[GitHub Security Advisories](https://github.com/tremeq/SupremeChat-Fork/security/advisories)

For full technical details, see complete security documentation.

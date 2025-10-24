# Security Policy

## Overview

This project implements and analyzes random number generators (RNGs), including cryptographically secure variants. While this is an educational project, we take security considerations seriously.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| 1.0.x   | Yes       |
| < 1.0   | No        |

## Critical Security Warnings

### IMPORTANT: Educational Purpose

This notebook is **for educational purposes only**. While it implements cryptographic concepts correctly, it should not be used as a security library in production systems.

### Do NOT Use For

- Production cryptographic key generation
- Real-world password generation systems
- Security-critical authentication systems
- Financial transaction randomness
- Production blockchain implementations

### Safe Uses

- Learning about entropy and randomness
- Understanding RNG algorithms
- Statistical analysis demonstrations
- Academic research and teaching
- Non-security simulations

## Security Best Practices Demonstrated

This notebook correctly demonstrates:

1. **Use of `secrets` module** for cryptographic operations
2. **Distinction between PRNG and CSPRNG**
3. **Statistical testing** of randomness quality
4. **Performance vs security trade-offs**

## Known Limitations

### 1. Custom RNG Implementations

The custom implementations (LCG, Xorshift) are for **educational purposes only**:
- Not suitable for cryptographic use
- May have undiscovered vulnerabilities
- Not reviewed by cryptographic experts

### 2. Simplified VRF

The VRF implementation is a **simplified simulation**:
- Not a production VRF implementation
- Lacks cryptographic proofs
- Missing key security features

### 3. Testing Scope

Statistical tests shown are not exhaustive:
- Full NIST test suite not implemented
- Some edge cases may not be covered
- Tests validate distribution, not unpredictability

## Reporting Security Issues

If you discover a security vulnerability in this educational project:

1. **Do NOT** open a public issue
2. Email the author privately (if available)
3. Or open a private security advisory on GitHub
4. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

## Security Recommendations for Users

### For Learning
- Use the notebook in isolated environments
- Don't rely on it for actual security decisions
- Understand the difference between educational and production code

### For Production Use

If you need cryptographic randomness in production:

```python
# CORRECT - Use Python's secrets module
import secrets

# Generate cryptographically secure random bytes
token = secrets.token_bytes(32)
hex_token = secrets.token_hex(16)
url_safe_token = secrets.token_urlsafe(32)

# Generate secure random integers
secure_number = secrets.randbelow(100)
```

```python
# WRONG - Don't use random module for security
import random

# This is NOT cryptographically secure!
token = random.randbytes(32)  # Predictable!
```

### External Libraries

For production cryptographic needs, use established libraries:
- **cryptography** - High-level cryptographic recipes
- **PyCryptodome** - Comprehensive cryptographic library
- **secrets** (standard library) - CSPRNG for Python 3.6+

## Cryptographic Algorithm Notes

### SHA256
- Implementation uses Python's hashlib (OpenSSL backend)
- This is production-grade
- Used correctly for demonstration purposes

### CSPRNG
- Uses Python's secrets module
- Backed by os.urandom()
- Sources entropy from OS (/dev/urandom on Unix)
- This is production-grade

### Custom PRNGs
- LCG and Xorshift are **NOT** cryptographically secure
- For educational purposes only
- Do not use in security contexts

## Responsible Disclosure

We appreciate responsible disclosure of security issues. We will:
- Acknowledge your report within 48 hours
- Provide an estimated timeline for fix
- Credit you in the security advisory (if desired)
- Notify users of security updates

## Updates and Patches

Security-related updates will be:
- Released as soon as possible
- Clearly marked in CHANGELOG.md
- Announced in GitHub releases
- Tagged with [SECURITY] in commit messages

## External Security Resources

For production cryptographic implementations, consult:
- [NIST Cryptographic Standards](https://csrc.nist.gov/)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/)
- [Python Cryptographic Services](https://docs.python.org/3/library/crypto.html)

## Disclaimer

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND. See the MIT License for full disclaimer.

**When in doubt, consult a cryptographic expert for security-critical implementations.**

---

Last Updated: 2025-01-24
Version: 1.0

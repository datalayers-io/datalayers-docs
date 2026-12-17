---
title: "Datalayers Password Policy"
description: "Introduces Datalayers password-strength policies and brute-force protection settings to help improve account authentication security."
---
# Datalayers Password Policy

Datalayers password policies define password-strength requirements and authentication security mechanisms, including password complexity rules and protection against brute-force attacks. These capabilities are suitable for deployments that need stronger account security or to meet basic security standards.

If your environment has multiple users, remote connections, or basic security compliance requirements, we recommend enabling password-strength and failed-login lockout policies.

## Use Cases

- Improve account security in the default authentication environment.
- Reduce risks from weak passwords and brute-force attacks.
- Meet internal enterprise security baselines or audit requirements.

## Configuration

The password policy is a global setting configured in the system configuration file. It is disabled by default and must be enabled manually.

### Configuration Example

```toml
# The configurations of authorization.
[server.auth]
# Password strength; supports three levels:
# weak: weak passwords, with no special requirements;
# moderate: at least 8 characters and at least three of the following: uppercase letters, lowercase letters, digits, and special characters;
# strong: at least 14 characters, including uppercase letters, lowercase letters, digits, and special characters.
# Default: weak
password_strength = "weak"

# Brute-force password protection.
# Format: "a/b/c", where a, b, and c are integers. After a consecutive failures,
# the user is blocked from attempting to log in again for b minutes. After each
# subsequent failure, the lockout duration increases by c minutes.
# Maximum a: 10; maximum b and c: 120 minutes.
# Default: 0/0/0, which disables brute-force protection.
password_lockout = "3/5/5"
```

## Notes

- Restart the service for password policy configuration changes to take effect.

## Related Documentation

- For authentication methods, see [Datalayers Connection Authentication Overview](./authentication/overview.md).
- For the access control system, see [Datalayers Access Control Overview](./rbac/overview.md).
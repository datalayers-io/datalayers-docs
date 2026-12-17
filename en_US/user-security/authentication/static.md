---
title: "Datalayers Static Authentication"
description: "Introduces the configuration, use cases, and limitations of Datalayers static authentication to help you quickly enable basic connection authentication."
---
# Datalayers Static Authentication

## Overview

Static authentication verifies identities using a preconfigured username and password. This mode provides basic connection authentication but no fine-grained permission control. Authenticated users receive elevated system privileges, so it is better suited to development and testing, single-user environments, or initial access.

## Configuration

```toml
# The configurations of authorization.
[server.auth]
# Authentication type; options: static/rbac/chain
# Default: "static"
type = "static"

# The username.
# Default: "admin".
username = "admin"

# The password.
# Default: "public".
password = "public"

# The provided JSON Web Token.
# Default: "871b3c2d706d875e9c6389fb2457d957".
jwt_secret = "871b3c2d706d875e9c6389fb2457d957"
```

After changing the configuration, restart the Datalayers service for the changes to take effect.

## Notes

- Users authenticated in static mode receive elevated system privileges.
- Set `server.auth.type` to `static` in the configuration file to enable static authentication.
- If your environment needs multi-user isolation or permission levels, we recommend switching to RBAC authentication.

## Related Documentation

- For more fine-grained authorization, see [Datalayers Access Control Overview](../rbac/overview.md).
- To improve credential security, see [Datalayers Password Policy](../password-policy.md).
- To protect the transport channel, see [Datalayers TLS Connection Encryption Configuration Guide](../tls.md).
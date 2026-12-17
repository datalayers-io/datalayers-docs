---
title: "Datalayers TLS Connection Encryption Configuration Guide"
description: "Shows how to configure TLS-encrypted connections for Datalayers, including server certificate configuration, service restart, and dlsql client access."
---
# Datalayers TLS Connection Encryption Configuration Guide

Datalayers supports Transport Layer Security (TLS) connections to protect network communications between clients and the server. Enabling TLS reduces security risks from transmitting credentials and data in plaintext.

We recommend enabling TLS to protect communications between clients and the server if your deployment has transport security, compliance auditing, or cross-network access requirements.

## Configuration

### Server Configuration

Enable TLS in the configuration file (including for HTTPS, PostgreSQL, and Arrow Flight SQL):

```toml
[server.tls]
# Server private key file path
key = "/etc/datalayers/certs/server.key"

# Server certificate file path
cert = "/etc/datalayers/certs/server.crt"
```

### Restart the Service

After completing the configuration, restart the Datalayers service for the changes to take effect.

## Applicable Scope

- HTTPS API access.
- Encrypted PostgreSQL connections.
- Encrypted Arrow Flight SQL connections.
- Production deployments that require transport encryption.

## Connect with `dlsql`

### Certificate Issued by a Certificate Authority

```shell
# Certificate issued by a CA (automatically verified by the system)
dlsql -h 127.0.0.1 -P 8360 -u admin -p public --tls
```

### Self-Signed Certificate

```shell
# Self-signed certificate (specify the CA certificate path)
dlsql -h 127.0.0.1 -P 8360 -u admin -p public --tls /path/to/ca.crt
```

## Related Documentation

- For authentication methods, see [Datalayers Connection Authentication Overview](./authentication/overview.md).
- For configuration details, see [TLS Configuration Fields](../admin/configuration-fields/server.md).
# Connect Tools over HTTPS

The Console normally uses plain HTTP, so an API key sent over the internet can be read along the way. **Encrypted API Access** adds a separate HTTPS address for tools that read the Console API with a key. It is off by default.

Your Console login stays at its current address and is not encrypted by this feature. For secure browser access, use [Private Console Access with Tailscale](../getting-started/private-console-access.md).

## Turn It On

You need to sign in with the administrator password.

1. Open **Settings → API & Integrations → Encrypted API Access**.
2. Turn on **HTTPS Access**. The first start builds a small container and can take a minute.
3. Copy the **HTTPS API Address** and the **Key Fingerprint**.
4. If the tool runs on another computer, allow TCP `8797` in the server's firewall. For access over the internet, also forward it on your router. Allow only the addresses that need it.
5. Under **API Keys**, create a key with only the access the tool needs. See [Scoped Console API Keys](../technical/console/api-keys.md).
6. Enter the address and key in the tool.

{% hint style="warning" %}
Before you accept the connection, check that the fingerprint in the tool matches the one in the Console exactly. The certificate is self-signed, so this check is what proves you reached your own server. If they differ, do not send the key.
{% endhint %}

Use a tool that can check a fingerprint. If yours only accepts certificates from a public authority, put the Console behind an HTTPS reverse proxy instead.

## What Tools Can Do

This address is for reading only:

- It accepts `GET` and `HEAD` requests, including live streams. A key with Read + Write access still cannot make changes through it.
- It needs an API key for everything except a basic health check and the public map marker images. Browser logins do not work, and the Console pages are not available there.
- Login, setup, Settings and Discord routes are blocked, even with a key.
- Ten rejected keys from one address within a minute block that address for 10 minutes.

## Limit Who Can Connect

To accept only certain addresses, edit `runtime/generated/tls-front.env` in the project directory. Set `DUNE_TLS_FRONT_ALLOW` to a comma-separated list of IP addresses or CIDR ranges:

```text
DUNE_TLS_FRONT_ALLOW=192.0.2.10,198.51.100.0/24
```

Then apply the change:

```bash
runtime/scripts/dune encrypted-api enable
```

An existing `ADMIN_ALLOWED_IPS` restriction on the Console also applies to these connections.

## Check or Turn It Off

```bash
runtime/scripts/dune encrypted-api status
runtime/scripts/dune encrypted-api fingerprint
runtime/scripts/dune encrypted-api disable
```

You can also turn off **HTTPS Access** in Settings. Remove the firewall and router rules if nothing else uses them.

## Keep the Same Fingerprint

The fingerprint survives restarts and Console updates. It changes only if the private key in `runtime/generated/tls-front` is lost or deleted, and every tool must then confirm the new one. Keep that folder private and backed up.

## If a Tool Cannot Connect

- **No response:** check that the switch is on, then check the firewall and router rules for TCP `8797`.
- **Fingerprint changed:** compare it with the one in Settings. If you did not delete or replace the key folder, find out why before you continue.
- **Key rejected:** check that the key is enabled, has not expired, and has the access the tool needs. **Settings → API Keys** shows its latest refusal. After repeated failures, wait 10 minutes.
- **Reading works but changes fail:** this is expected, because the HTTPS address is for reading only.

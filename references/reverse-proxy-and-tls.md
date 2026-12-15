# Reverse proxy and TLS

How a Passbolt server behaves behind a TLS reverse proxy (Caddy or nginx in
front), and what goes wrong when clients and the proxy disagree.

## One canonical address

Passbolt is built around one base address (`APP_FULL_BASE_URL` in the Docker
image). Pages contain absolute URLs to it, so every script and API call in
the page goes to that host name. Any other name, or a bare IP address, loads
the page shell only: the browser then fails silently or blank.

Consequences:

- Clients must reach the server by the configured host name, which must
  resolve to the proxy. Without DNS for an internal name, add it to
  `/etc/hosts`.
- `curl --resolve <name>:443:<proxy-address>` reaches the proxy by IP while
  sending the right host name, for testing.
- A browser that resolves the name differently from the rest of the machine
  (encrypted DNS, or a public record pointing elsewhere) reaches a different
  door than the CLI tools, and the symptoms look like a server fault.

## Certificates: the name matters

- TLS clients send the server name they expect (SNI) only when they connect
  by name. A bare-IP connection sends no server name, and the proxy must
  still choose a certificate.
- In Caddy, a `default_sni` block makes those connections work:

  ```
  {
      default_sni passbolt.example.com
  }
  ```

  That setting answers connections that send no server name; it does not
  add a second address. Every client is still set up with the one canonical
  address from the section above.

- A certificate that lists the IP address is not enough: the proxy also
  routes by host name, and an IP request carries none. List every name and
  address the server is reached by in the site block.

## Proxy TLS vs backend TLS

An old nginx ingress controller proxies TLS 1.0 to 1.2 to its backends by
default. A backend accepting TLS 1.3 only fails the handshake with
"tlsv1 alert internal error", showing up as intermittent 400 and 502
responses.

The first half of this check reads an nginx configuration. A stack built from this repository's templates has no nginx: its front is Caddy
(`Caddyfile.example` in this skill), whose own TLS client offers TLS 1.3 to the backend, so the version mismatch described above does not arise there — on such a stack only the second half applies.

Check both sides:

```bash
# what the proxy allows towards backends
NGINX_CONF=/etc/nginx/nginx.conf        # your nginx config path
grep proxy_ssl_protocols "$NGINX_CONF"  # look for TLSv1.3
# what the backend accepts
BACKEND=passbolt-backend.example.com    # the backend address
# "Protocol" and ":" are spaced differently across OpenSSL versions; match both
echo | openssl s_client -connect "$BACKEND:443" -servername passbolt.example.com | \
  grep -E "Protocol *:?"
```

Fix with an nginx ingress annotation:

```
nginx.ingress.kubernetes.io/proxy-ssl-protocols: "TLSv1.2 TLSv1.3"
```

## Clients cache the server key

Each Passbolt client stores the server's OpenPGP key. After regeneration,
clients holding the old key fail authentication — in some browsers and not
others. See `server-key-regeneration.md`.

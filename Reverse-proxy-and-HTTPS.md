# Reverse proxy and HTTPS

## Compose

The bundled Caddy proxy terminates TLS. Set a domain that points at the host and ports 80 and 443 free:

```sh
OPENOKR_DOMAIN=okr.example.com ./openokr up
```

Without a domain it serves plain HTTP on http://localhost.

## Behind a CDN or load balancer

The app reads the caller's address from a header your proxy writes. If it reads the wrong one, every visitor shares one address and one person can use up the sign-in limit for everybody.

1. Sign in from a phone on mobile data.
2. Open `/account/security`. The top session shows the address the instance placed you at.
3. If it shows your CDN's address or nothing, set one of the variables below.

| Variable | Use |
|---|---|
| `OPENOKR_TRUSTED_PROXY_HOPS` | Number of proxies in front. Default 1, range 0 to 10 |
| `OPENOKR_TRUSTED_PROXIES` | Addresses or CIDR ranges to trust. `0.0.0.0/0` is refused |
| `OPENOKR_CLIENT_ADDRESS_HEADER` | A header such as `cf-connecting-ip` |

Set at most one. Setting two stops the boot and names the variable.

## Timeouts

Live updates use server-sent event streams that send a comment every 25 seconds. Keep the proxy idle timeout at 60 seconds or more.

## Full details

- [docs/install/behind-a-proxy.md](https://github.com/open-okr/open-okr/blob/main/docs/install/behind-a-proxy.md)
- [docs/install/compose.md](https://github.com/open-okr/open-okr/blob/main/docs/install/compose.md)
- [docs/install/cloud.md](https://github.com/open-okr/open-okr/blob/main/docs/install/cloud.md) (Cloudflare notes)

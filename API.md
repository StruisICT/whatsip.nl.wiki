# API

Free, no-key, CORS-enabled endpoints. All responses are `no-store` — nothing is logged or cached. Please be reasonable with request volume.

## `GET /ip`

Plain-text IP, built for the command line:

```bash
curl whatsip.nl/ip
203.0.113.42
```

Returns whichever address you reached the edge with (IPv4 or IPv6), taken from Cloudflare's `CF-Connecting-IP` header. `Access-Control-Allow-Origin: *`.

## `GET /api/info`

Connection metadata as JSON:

```bash
curl -s whatsip.nl/api/info
```

```json
{
  "ip": "203.0.113.42",
  "family": "IPv4",
  "asn": 1136,
  "org": "KPN B.V.",
  "country": "NL",
  "city": "Amsterdam",
  "region": "North Holland",
  "timezone": "Europe/Amsterdam",
  "colo": "AMS",
  "httpProtocol": "HTTP/2",
  "tlsVersion": "TLSv1.3",
  "reverseDns": "example.rev.dns.provider.net"
}
```

All fields come from Cloudflare's edge request metadata (`request.cf`) except `reverseDns`, which is a PTR lookup done at the edge via DNS-over-HTTPS (`cloudflare-dns.com`). Fields that aren't available are omitted or `null`.

## `GET /api/headers`

Your request headers echoed back as JSON, with cookies redacted:

```bash
curl -s whatsip.nl/api/headers
```

## Notes

- There is no authentication, no rate-limit key, and no SLA — it's a free utility.
- Accuracy of geo/ASN data is whatever Cloudflare's database says; city-level location is approximate by nature.
- If you self-host (see [[Self-Hosting]]), you get the exact same endpoints on your own domain automatically — they're just files in `functions/`.

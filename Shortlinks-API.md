A URL shortener/bypass API for [Pahe - Auto continue shortlinks](https://greasyfork.org/scripts/593212-pahe-auto-continue-links), only allowed origins and destinations are stored.

## Global Config

| Item | Value |
|------|-------|
| **Base URL** | `https://shortlinks.zencore.fun` |
| **Rate Limit** | 100 requests/minute per IP (Cloudflare Rate Limiter) |
| **CORS** | Reflects request `Origin`; allows `GET`, `POST`, `OPTIONS` |
| **Content-Type** | `application/json` required for `POST` |

### Allowed Origins (shortlink)
`oii.la`, `tpi.li`, `srnky.com`, `clksz.com`, `pahe.plus`, `intercelestial.com`, `en.mrproblogger.com`, `speedy-links.com`
(includes subdomains: `*.clksz.com`, etc.)

### Allowed Destinations
`send.now`, `1fichier.com`, `1024tera.com`, `gdflix.io`, `gdflix.dev`, `mega.nz`, `vik1ngfile.site`, `vikingfile.com`, `pahe.plus`, `ouo.io`, `ouo.press`, `rentry.org`

---

## GET /api/check

Resolves a shortlink to its final destination URL.

**Use case**: Check where a short link redirects before visiting.

### Query Parameters
| Param | Required | Description |
|-------|----------|-------------|
| `url` | Yes | Full shortlink (e.g. `https://clksz.com/abc123`) |

### Response Body
```json
// Success - resolved (200)
{ "status": "ok", "destination": "https://send.now/xyz789" }

// Success - not found (404)
{ "status": "not_found" }

// Error (400)
{ "status": "error", "message": "Invalid shortlink" }
```

### Status Codes
| Code | Reason |
|------|--------|
| 200 | Resolved successfully |
| 404 | Shortlink not found in KV |
| 400 | `url` missing, invalid, or not in allowed patterns |
| 429 | Rate limit exceeded (100/min) |
| 500 | Internal error |

---

## POST /api/save

Creates a new shortlink -> destination mapping.

**Use case**: Register a new short link pointing to an allowed file host.

### Request Body
```json
{ "shortlink": "https://clksz.com/new-link", "destination": "https://send.now/file123" }
```

### Response Body
```json
// Success (201)
{ "status": "ok" }

// Errors (400/409)
{ "status": "error", "message": "Invalid shortlink" }
{ "status": "error", "message": "Destination must use https://" }
{ "status": "error", "message": "Shortlink already exists" }
```

### Validation Rules
- `shortlink`: must match allowed origins; max 500 bytes key
- `destination`: must be HTTPS; must match allowed destinations; max 2048 chars
- Cannot be self-referential (shortlink == destination)

### Status Codes
| Code | Reason |
|------|--------|
| 201 | Created successfully |
| 400 | Invalid JSON, missing fields, bad URL, non-HTTPS destination |
| 409 | Shortlink already exists in KV |
| 429 | Rate limit exceeded |
| 500 | Internal error |

---

## GET /api/links

Lists all stored shortlinks (paginated).

**Use case**: Audit/inventory of created links.

### Query Parameters
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `prefix` | No | (all) | Filter by hostname prefix (e.g. `clksz.com`) |
| `limit` | No | 100 | Items per page (1-500) |
| `cursor` | No | (first) | Pagination token |

### Response Body
```json
{
  "status": "ok",
  "links": [
    { "key": "clksz.com/abc123", "destination": "https://send.now/xyz789" }
  ],
  "cursor": "next-page-token",
  "list_complete": false
}
```

### Requirements
- `Origin` header must be in allowed origins

### Status Codes
| Code | Reason |
|------|--------|
| 200 | List returned |
| 400 | Invalid `limit` |
| 403 | `Origin` not allowed |
| 429 | Rate limit exceeded |
| 500 | Internal error |

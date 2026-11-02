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

---

## POST /api/titles

Stores or merges the download links for a single torrent title.

**Use case**: Associate a release title with its host links; re-sending the same title only adds new links.

### Request Body
```json
{
  "title": "Shaun.the.Sheep.The.Beast.of.Mossy.Bottom.2026.720p.10bit.WEBRip.6CH.x265.HEVC-PSA",
  "links": [
    "https://send.now/abc",
    "https://1fichier.com/?xyz"
  ]
}
```

### Response Body
```json
// Success - created (200)
{ "status": "ok", "title": "Shaun.the.Sheep...", "created": true, "added": 2, "total": 2 }

// Success - merged (200)
{ "status": "ok", "title": "Shaun.the.Sheep...", "created": false, "added": 1, "total": 3 }

// Validation error (400)
{
  "status": "error",
  "message": "Invalid title",
  "errors": [
    { "field": "links[0]", "message": "Link must be a valid https:// URL" }
  ]
}
```

### Validation Rules
- `title`: non-empty string; max 512 chars; no control characters
- `links`: non-empty array; max 50 links per request; each must be a valid `https://` URL up to 2048 chars, without embedded credentials
- Duplicate links are ignored and existing links are preserved (merge)
- Max 100 links per title after merge
- Title matching is case-insensitive and whitespace-normalized, but punctuation is preserved

### Status Codes
| Code | Reason |
|------|--------|
| 200 | Created or merged successfully |
| 400 | Invalid JSON, invalid title/links, or too many links |
| 403 | `Origin` not allowed |
| 429 | Rate limit exceeded |
| 500 | Internal error |

---

## POST /api/titles/lookup

Returns the stored links for multiple torrent titles in a single request.

**Use case**: Batch-resolve several release titles after scraping.

### Request Body
```json
{
  "titles": [
    "Shaun.the.Sheep.The.Beast.of.Mossy.Bottom.2026.720p.10bit.WEBRip.6CH.x265.HEVC-PSA",
    "Animal.Control.S05E05.1080p.10bit.WEBRip.6CH.x265.HEVC-PSA"
  ]
}
```

### Response Body
```json
{
  "status": "ok",
  "results": [
    { "title": "Shaun.the.Sheep...", "found": true, "links": ["https://send.now/abc"] },
    { "title": "Animal.Control...", "found": false, "links": [] }
  ]
}
```

### Validation Rules
- `titles`: non-empty array; max 100 titles per request
- Each title: non-empty string up to 512 chars
- Results preserve the input order; missing titles return `found: false` with an empty `links` array

### Status Codes
| Code | Reason |
|------|--------|
| 200 | Lookup completed |
| 400 | Invalid JSON or invalid titles |
| 429 | Rate limit exceeded |
| 500 | Internal error |

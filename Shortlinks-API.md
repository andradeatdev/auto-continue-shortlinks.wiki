A URL bypass API for [Pahe - Auto continue shortlinks](https://greasyfork.org/scripts/593212-pahe-auto-continue-links), only allowed origins and destinations are stored.

## Global Config

| Item | Value |
|------|-------|
| **Base URL** | `https://shortlinks.zencore.fun` |
| **Rate Limit** | 100 requests/minute per IP (Cloudflare Rate Limiter) |
| **CORS** | Reflects only origins in the allowlist; allows `GET`, `POST`, `OPTIONS` |
| **Content-Type** | `application/json` required for `POST` |

Requests from an `Origin` outside the allowlist are rejected with `403`
(`/api/save`, `/api/report`, `/api/titles`, `/api/titles/lookup`, `/api/links`,
`/api/check`).

### Allowed Origins (shortlink)
`oii.la`, `tpi.li`, `srnky.com`, `clksz.com`, `pahe.plus`, `intercelestial.com`, `en.mrproblogger.com`, `speedy-links.com`, `f95zone.to`, `online-fix.me`, `link.snipcash.com`, `exeygo.com`
(includes subdomains: `*.clksz.com`, etc.)

### Allowed Destinations
`send.now`, `1fichier.com`, `1024tera.com`, `gdflix.io`, `gdflix.dev`, `gdflix.vip`, `gdflix.net`, `mega.nz`, `vik1ngfile.site`, `vikingfile.com`, `pahe.plus`, `ouo.io`, `ouo.press`, `rentry.org`, `rentry.co`, `bzzhr.to`, `pixeldrain.com`, `workupload.com`, `datanodes.to`, `gofile.io`, `mxdrop.click`, `uploadhaven.com`, `flycutlink.com`, `drive.google.com`

Destinations are validated structurally (real `https://` URL, no embedded
credentials, no control characters, public hostname, no fragment) and must
match this allowlist. Stored destinations are re-validated on read, so a link
never resolves to a host outside this list.

### Authentication (optional)

Write endpoints accept an optional bearer token. Authentication is disabled by
default; when a token secret is set, requests must include it:

```http
Authorization: Bearer <token>
```

`X-API-Key: <token>` is accepted as an alternative.

| Status | Secret | Protects |
|--------|--------|----------|
| **disabled** | `WRITE_TOKEN` | `POST /api/save`, `POST /api/report`, `POST /api/titles` |
| **disabled** | `ADMIN_TOKEN` | `GET /api/links` |

While disabled, those endpoints accept requests without credentials and do not
verify tokens.

### Security configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `VERIFY_DESTINATIONS` | `true` | Probes the destination before saving. Only an unambiguous `404`/`410` blocks the save (`422`). Timeouts, `403`, `429`, `5xx` and unlisted redirects are treated as unknown and allowed (fail-open). Set to `false`, `0`, `off` or `no` to disable the probe |
| `WRITE_TOKEN` | (unset) | Enables authentication on write endpoints |
| `ADMIN_TOKEN` | (unset) | Enables authentication on `/api/links` |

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
| 403 | `Origin` not allowed |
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

// Errors (400/409/422)
{ "status": "error", "message": "Invalid shortlink" }
{ "status": "error", "message": "Invalid destination" }
{ "status": "error", "message": "Destination equals shortlink" }
{ "status": "error", "message": "Shortlink already exists" }
{ "status": "error", "message": "Destination not found" }
```

### Validation Rules
- `shortlink`: must match allowed origins; max 500 bytes key
- `destination`: must be a well-formed `https://` URL, without embedded
  credentials or control characters, on a public hostname, without a fragment;
  must match allowed destinations; max 2048 chars
- The destination is probed before saving (unless `VERIFY_DESTINATIONS=false`);
  a definitive `404`/`410` returns `422`
- Cannot be self-referential (shortlink == destination)

### Status Codes
| Code | Reason |
|------|--------|
| 201 | Created successfully |
| 400 | Invalid JSON, missing fields, bad URL, non-HTTPS destination |
| 401 | `WRITE_TOKEN` configured and token missing/invalid |
| 403 | `Origin` not allowed |
| 409 | Shortlink already exists in KV |
| 422 | Destination responded `404`/`410` |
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
- If `ADMIN_TOKEN` is configured, send `Authorization: Bearer <token>` (or `X-API-Key`)

### Status Codes
| Code | Reason |
|------|--------|
| 200 | List returned |
| 400 | Invalid `limit`, `prefix` or `cursor` |
| 401 | `ADMIN_TOKEN` configured and token missing/invalid |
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
- `links`: non-empty array; max 50 links per request; each must be a valid `https://` URL up to 2048 chars, without embedded credentials, and must match an allowed destination
- Links outside the destination allowlist are rejected with `400`
- Duplicate links are ignored and existing links are preserved (merge)
- Max 100 links per title after merge
- Title matching is case-insensitive and whitespace-normalized, but punctuation is preserved
- If `WRITE_TOKEN` is configured, send `Authorization: Bearer <token>` (or `X-API-Key`)

### Status Codes
| Code | Reason |
|------|--------|
| 200 | Created or merged successfully |
| 400 | Invalid JSON, invalid title/links, or too many links |
| 401 | `WRITE_TOKEN` configured and token missing/invalid |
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
    {
      "title": "Project.Hail.Mary.2026.1080p.10bit.WEBRip.6CH.x265.HEVC-PSA",
      "found": true,
      "links": ["https://send.now/abc", "https://1fichier.com/?xyz"],
      "parts": [
        { "title": "Project...-PSA",         "part": null,      "links": ["https://send.now/abc"] },
        { "title": "Project...-PSA 1",       "part": 1,         "links": ["https://1fichier.com/?xyz"] },
        { "title": "Project...-PSA.torrent", "part": "torrent", "links": ["https://mega.nz/file/..."] }
      ]
    },
    { "title": "Animal.Control...PSA 1", "found": false, "links": [] }
  ]
}
```

### Validation Rules
- `titles`: non-empty array; max 100 titles per request
- Each title: non-empty string up to 512 chars
- Results preserve the input order; missing titles return `found: false` with an empty `links` array
- Stored links are re-checked against the destination allowlist before being returned

### Part Grouping
- `parts` is returned **only when the queried title is a base title** (no part suffix)
- Each entry maps the stored title to its own links:
  - base row → `part: null`
  - numbered part → `part: 1`, `part: 2`, ...
  - `.torrent` file → `part: "torrent"`
- Order: `part: null` first, then part numbers ascending, then `part: "torrent"`
- `links` remains the deduplicated union of every entry, so existing clients keep working
- Querying a specific part (`...PSA 1`, `...PSA.torrent`) returns only `links`, never `parts`
- Base title with nothing stored returns `{ "found": false, "links": [], "parts": [] }`

### Suffix Recognition
- Space + number: `...PSA 1`
- Dot + 1-3 digits: `...PSA.1`
- Parentheses/brackets + 1-3 digits: `...PSA (1)`, `...PSA [1]`
- `.torrent` extension: `...PSA.torrent` — the only file extension recognized
- Numbers are limited to 1-3 digits, so years (`.2026`) and resolutions (`.1080p`) are not treated as parts
- A numbered part saved as a torrent (`...PSA 1.torrent`) is labeled with its number, not `"torrent"`

### Matching
- Exact title wins; otherwise lookup falls back to the same part in another recognized variant, then to the base row
- Querying a specific part never returns links from other parts

### Status Codes
| Code | Reason |
|------|--------|
| 200 | Lookup completed |
| 400 | Invalid JSON or invalid titles |
| 403 | `Origin` not allowed |
| 429 | Rate limit exceeded |
| 500 | Internal error |

# bannedbible

Static site for [bannedbible.com](https://bannedbible.com): a King James Bible reader, a basic low-bandwidth reader, multilingual Good News pages with PDF downloads, and a client-side text encryption tool.

## Structure

- `index.html`, `style.css`, `app.js` — main Bible reader (book/chapter navigation and full-text search over `KJVPCE.json`)
- `kjv/` — basic static reader, one HTML file per chapter, for low-bandwidth connections
- `v/` — additional static Bible text
- `goodnews/` — Good News pages and Bible PDFs in several languages
- `crypto/` — browser-only encrypt/decrypt tool (Web Crypto, AES-256-GCM, PBKDF2); nothing is sent to a server
- `KJB-PCE-MINION.pdf`, `KJVPCE.json` — downloadable Bible PDF and the reader's data file

## Running locally

Any static file server works, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. The crypto tool requires a secure context (HTTPS or localhost) for the Web Crypto API.

## Verifying downloads

SHA-256 checksums for the Bible data file and PDFs are in `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS
```

## Security notes

- No third-party scripts, analytics, or tracking; pages carry Content-Security-Policy and `no-referrer` meta tags.
- Search highlighting escapes text before inserting markup.
- The crypto tool runs entirely in the browser; see `crypto/index.html` for its CSP.

## License

See `LICENSE`. The King James Version text is public domain.

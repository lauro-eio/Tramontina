# Tramontina HTML → Vercel

Publish root is **`site/`** ([`../POLICIES.md`](../POLICIES.md)).

| Piece | Path |
| --- | --- |
| Hub | [`site/index.html`](site/index.html) |
| Themes | [`site/themes/{code}/`](site/themes/) |
| Vercel | [`vercel.json`](vercel.json) → `outputDirectory: site` + public-slug rewrites |

## Local preview

```bash
python3 -m http.server 8765 --directory site
```

Or open `site/index.html` (`file://` — cards link to `…/index.html`).

## Ship

```bash
cd special-projects/Tramontina
git add site vercel.json
git commit -m "Publish Tramontina under site/"
git push
```

Do **not** publish into `global-leadership-preview` or `go2-view`.

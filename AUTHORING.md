# Authoring — Tramontina themes

Policies: [`../POLICIES.md`](../POLICIES.md). Program math: [`PROGRAM.md`](PROGRAM.md).  
**Frozen schema:** [`site/themes/WORKSHOP-SCHEMA.md`](site/themes/WORKSHOP-SCHEMA.md).

## Locked conventions

- **Publish tree:** `site/themes/` (Vercel root = `site/`)
- **Folders:** 3-letter codes (`gty`, `tcm`, `hwf`) — what you manage day to day
- **Public URLs:** long slugs on Vercel (`/negociacion-tactica/…`) — what participants get
- **No root aliases** — open hubs via `site/index.html` → `themes/gty/index.html`
- **Cierre:** `site/themes/cierre/{jul|oct|feb}/`
- Structure: `{code} → group-a|b → leadership-session | coaching-session` (`speaking/` under coaching)

### Public slug map

| Code | Public slug |
| --- | --- |
| gty | `/negociacion-tactica/` |
| tcm | `/adaptabilidad-operativa/` |
| hwf | `/how-to-win-friends/` |

### Instructor hub UX

| Control | Target |
| --- | --- |
| **Abrir** | Local `facilitador.html` / deck / role-play |
| **Copiar** | Absolute public path, e.g. `/negociacion-tactica/group-a/leadership-session/` |

### Notes

Only under `site/themes/{code}/_source/`. Do not deploy `_source/` or `data/` (see `.vercelignore`).

## Start a new theme

1. Copy `site/themes/_template/` → `site/themes/{code}/` (3 letters).
2. Set commercial title + **public slug** in README.
3. Add Vercel rewrite: `/{public-slug}/:path*` → `/themes/{code}/:path*` (paths are relative to `site/`).
4. Wire hub Copiar to absolute public paths.
5. Update SHARE-URLS + [`site/index.html`](site/index.html).

## Patterns to copy

| Need | Copy from |
| --- | --- |
| Full workshop + hub | `site/themes/gty/` |
| Leadership hybrid | `site/themes/gty/group-b/leadership-session/` |
| Leadership interfuncional | `site/themes/gty/group-a/leadership-session/` |
| Coaching + PY | `site/themes/gty/group-a/coaching-session/` |
| Dual-group leadership | `site/themes/tcm/group-{a,b}/leadership-session/` |
| Cierre bloque | `site/themes/cierre/bloque-01/` (also `bloque-02/`, `bloque-03/`) |

## Do not

- Put workshop folders at repo root
- Commit `data/`
- Put notes next to shipped HTML
- Copiar relative paths for participant landings (always use the public slug)

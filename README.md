# dockerhub-popularity-data

![dockerhub-popularity-data](assets/banner-1.png)

A cheatsheet for Docker Hub's public v2 API — the search and repository-lookup endpoints, no
login required — plus a live field check of the one assumption people make about it without
testing: that the star count on an image's page says anything about how widely it's actually
used. It mostly doesn't, and the gap is measured below, not asserted.

Companion piece (the narrative version — three million pulls, 40 stars, and why the "official"
Docker images turned out to have the *worse* ratio, not the better one):
[dev.to/ronin13 — I Tried to Rank MCP Docker Images by Stars. The Numbers Made No
Sense.](https://dev.to/ronin13/i-tried-to-rank-mcp-docker-images-by-stars-the-numbers-made-no-sense-38hj)

## Endpoints (public, keyless, no token)

| purpose | endpoint | notes |
|---|---|---|
| search repositories | `GET hub.docker.com/v2/search/repositories/?query={q}&page_size=100&page={n}` | ranked by Docker Hub's own relevance scoring, not by pulls or stars; **caps at 200 results total for anonymous requests** (2 pages of 100) — a logged-in request can page further, this can't |
| repository details | `GET hub.docker.com/v2/repositories/{namespace}/{name}/` | `namespace` defaults to `library` for official images, e.g. `library/postgres` |
| repository tags | `GET hub.docker.com/v2/repositories/{namespace}/{name}/tags?page_size=10&ordering=last_updated` | each tag carries `full_size`, `digest`, and per-architecture image info (`os`/`architecture`) |

Fields that matter on a repository object: `star_count`, `pull_count`, `is_official`,
`is_automated`, `last_updated`, `description`/`short_description`. `last_updated` is **only
present in lookup mode** — the search endpoint omits it entirely.

## The live comparison (checked 2026-12-14, keyless)

```bash
curl -s "https://hub.docker.com/v2/search/repositories/?query=mcp&page_size=5" | python3 -m json.tool
```

| image | stars | pulls | pulls per star |
|---|---|---|---|
| `mcp/playwright` | 40 | 3,213,066 | ~80,000 |
| `mcp/grafana` | 23 | 1,304,087 | ~57,000 |
| `mcp/notion` | 39 | 323,708 | ~8,300 |
| `mcp/clickhouse` | 3 | 415,960 | ~139,000 |
| `ollama/ollama` | 1,629 | 212,892,884 | ~130,700 |
| `n8nio/n8n` | 1,395 | 299,668,919 | ~214,800 |
| `qdrant/qdrant` | 121 | 65,454,268 | ~540,900 |
| `chromadb/chroma` | 76 | 9,752,003 | ~128,300 |
| `library/postgres` (official, control) | 15,072 | 13,217,974,240 | **~877,000** |
| `library/nginx` (official, control) | 21,447 | 13,720,201,896 | **~640,000** |

The two official control images — the ones Docker's own UI surfaces most prominently — have a
*worse* pulls-per-star ratio than every community image above them. The likely mechanism: most of
postgres's and nginx's 13 billion-plus pulls are automatic (`FROM postgres:17` in someone else's
Dockerfile, re-pulled on every CI run), not a human visiting the page at all. Stars need a logged
in person on that exact page; pulls don't need a person at all.

For scale against the platform where these same projects *do* get starred: n8n sits around
190,000–201,000 GitHub stars depending on which tracker and date you check (OSS Insight and Star
History disagree by several thousand — not independently re-verified here, `api.github.com/repos/*`
is 403 from this check's environment), versus 1,395 on Docker Hub for the identical project.
Two to three orders of magnitude apart, on the same codebase, same community — just two different
places to click a button.

## One-command check

```bash
# Compare any image's stars-per-pull ratio
IMG="ollama/ollama"   # or "library/postgres", or "mcp/grafana"
curl -s "https://hub.docker.com/v2/repositories/$IMG/" | python3 -c "
import json, sys
d = json.load(sys.stdin)
stars, pulls = d.get('star_count', 0), d.get('pull_count', 0)
print(f\"{d.get('name')}: stars={stars} pulls={pulls} pulls/star={pulls // max(stars,1)}\")"
```

```bash
# Search mode, with the 200-result anonymous cap in view
curl -s "https://hub.docker.com/v2/search/repositories/?query=mcp&page_size=100&page=1" \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['count'])"
# 23891 total matches reported, but anonymous search can only page through 200 of them
```

## Caveats

- GitHub star figures quoted above are from web search against third-party trackers, not a live
  `api.github.com` fetch (`/repos/*` and `/users/*` returned 403 from the environment this was
  checked in; only `/search/*` and `/rate_limit` answered). Treat them as directional, not exact
  — the trackers themselves vary by thousands depending on snapshot date.
- Pull/star counts move while you read them: a repeat lookup on `mcp/dockerhub` ~90 seconds apart
  returned 200,517 (search mode) vs 200,577 (lookup mode) pulls — not a bug, just a live counter;
  don't treat any number here as frozen.
- `is_automated` is a legacy signal: it's still `true` for publishers who set up Docker Hub
  Automated Builds before the 2021 policy change (`jlesage/firefox`, `linuxserver/sonarr`), and
  `false` for essentially everything published since — so it tells you about a publisher's
  signup date more than about build trustworthiness today.
- Docker Hub's search ranking is not pulls, not stars, and undocumented — don't assume the top
  result for a query is the most-used image for that technology.
- Anonymous search is capped at 200 results; a `count` field well above 200 (23,891 for `mcp`,
  here) does not mean you can page through all of them without authenticating.

If you need this normalized into one table across many images on a schedule — rather than
hand-running `curl` — [Docker Hub Scraper &
API](https://apify.com/ponderable_hydrometer/dockerhub-search) on Apify does the search/lookup/
tags calls above and adds `official`/`automated` flags per row; keyless, same endpoints as this
cheatsheet.

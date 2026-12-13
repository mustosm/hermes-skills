# daily-tech-briefing

A weekday tech alert for engineers, delivered by [Hermes Agent](https://github.com/NousResearch/hermes-agent) to Telegram (or any channel Hermes supports).

A small script collects raw candidates every morning; the agent filters them down to the 5-7 items
worth your time, with one line each and a link. It skips funding news, politics, hype repos and
CVEs in projects nobody runs, and never repeats yesterday's items.

**Sources:** Hacker News, Lobsters, GitHub trending, GitHub releases of your watchlist, new versions
from [endoflife.date](https://endoflife.date), AI lab news feeds, new Hugging Face models,
engineering-management reads (optional), CISA KEV and critical NVD CVEs.

**Requirements:** Python 3.8+, standard library only. No API key, no secret, no environment
variable: the script only reads public endpoints (one anonymous GitHub API call per watched repo,
so keep `release_watchlist` under ~40 repos).

## Sample output

> **Daily Tech Alert — Dec 14**
>
> **[Breaking]**
> - **CVE-2026-XXXXX in OpenSSH added to CISA KEV** — pre-auth RCE now actively exploited; patch to 10.2p1. → https://nvd.nist.gov/...
> - **PostgreSQL 19.2** — fixes a logical replication data-loss bug. → https://www.postgresql.org/...
>
> **[AI Labs]**
> - **Mistral: new open-weight model** — Apache 2.0, strong on code at a small size. → https://mistral.ai/...
>
> **[New Open Source]**
> - **owner/repo** — what it does and why it is notable. → https://github.com/owner/repo
>
> **[Management]**
> - **On writing engineering strategy** — why most strategies fail and a lightweight template. → https://...

## Install

```bash
hermes skills install mustosm/hermes-skills/skills/daily-tech-briefing
```

Then tell your agent: **"Set up the daily tech briefing."** It copies the script, asks what you
want to follow, writes the config and creates the scheduled job.

### Manual setup

```bash
SKILL_DIR=~/.hermes/skills/daily-tech-briefing   # adjust if installed under a category folder
cp "$SKILL_DIR/scripts/tech_feed.py" ~/.hermes/scripts/
cp -n "$SKILL_DIR/config.example.json" ~/.hermes/scripts/tech_feed_config.json
$EDITOR ~/.hermes/scripts/tech_feed_config.json
python3 ~/.hermes/scripts/tech_feed.py | head -60   # check the feed

hermes cron create "0 7 * * 1-5" --name "Daily Tech Briefing" \
  --skill daily-tech-briefing --script tech_feed.py \
  --continuity --no-wrap-response --deliver telegram \
  "Run the daily-tech-briefing skill on the raw tech feed injected below."
```

## Configuration

`~/.hermes/scripts/tech_feed_config.json` (start from [`config.example.json`](config.example.json)):

| Key | What it does |
|---|---|
| `reader_profile` | Free text: who you are and what you care about. The agent follows it. |
| `always_report` | Projects whose every minor/major release must be reported. |
| `release_watchlist` | GitHub repos (`owner/repo`, or `{"repo": ..., "tag_prefix": ...}`). |
| `eol_products` | Projects without GitHub releases, by [endoflife.date](https://endoflife.date) slug. |
| `ai_lab_feeds`, `hf_authors` | AI lab RSS feeds and Hugging Face organisations. |
| `management_feeds`, `management_queries` | Engineering-management section. Leave both empty to disable it. |
| `hn_min_points`, `hn_max`, `lobsters_max`, `github_trending_max`, `cve_max` | Volume knobs. `0` disables trending or CVEs. |
| `cve_noise` | Substrings that drop a CVE (e.g. WordPress plugins). |

A section whose config is empty is skipped. The window is the last 26 hours (74 on Mondays, to cover
the weekend).

## Cost

One agent run per weekday, on a feed of roughly 4-6k tokens (about 14 KB with the example config). With a cheap model (e.g. DeepSeek
V4 Flash on OpenRouter) that is well under $1 a month.

## License

MIT

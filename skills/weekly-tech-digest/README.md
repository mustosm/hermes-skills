# weekly-tech-digest

A weekly reading list for engineers and engineering managers, delivered by
[Hermes Agent](https://github.com/NousResearch/hermes-agent) to Telegram (or any channel Hermes supports).

Every Sunday, a small script collects the week's posts from the writers and blogs you follow, plus
the top Hugging Face papers and biggest Hacker News stories. The agent picks the 8-12 pieces worth
your reading time (essays, post-mortems, architecture write-ups) and says in one or two sentences
what you will learn from each. It never recommends the same piece twice.

Depth, not news: pairs well with [`daily-tech-briefing`](../daily-tech-briefing).

**Requirements:** Python 3.8+, standard library only. No API key, no secret, no environment
variable: the script only reads public feeds and APIs.

## Sample output

> **Weekly Tech Digest — week of Dec 7**
>
> **[Management & Leadership]**
> - **Writing an engineering strategy** (Will Larson) — why most strategies fail to change decisions, and a five-part template that does. → https://lethain.com/...
>
> **[Engineering]**
> - **How we lost an hour of writes** (Cloudflare) — a post-mortem on a config push that bypassed staged rollout, and the guardrails added since. → https://blog.cloudflare.com/...
>
> **[AI]**
> - **What agents actually do in production** (Simon Willison) — notes from real deployments: where tool use helps and where it quietly fails. → https://simonwillison.net/...
>
> **[Worth a look]**
> - HN: a long discussion on on-call compensation across companies. → https://news.ycombinator.com/...

## Install

```bash
hermes skills install mustosm/hermes-skills/skills/weekly-tech-digest
```

Then tell your agent: **"Set up the weekly tech digest."** It copies the script, asks what you want
to read, writes the config and creates the scheduled job.

### Manual setup

```bash
SKILL_DIR=~/.hermes/skills/weekly-tech-digest   # adjust if installed under a category folder
cp "$SKILL_DIR/scripts/weekly_feed.py" ~/.hermes/scripts/
cp -n "$SKILL_DIR/config.example.json" ~/.hermes/scripts/weekly_feed_config.json
$EDITOR ~/.hermes/scripts/weekly_feed_config.json
python3 ~/.hermes/scripts/weekly_feed.py | head -80   # check the feed

hermes cron create "0 14 * * 0" --name "Weekly Tech Digest" \
  --skill weekly-tech-digest --script weekly_feed.py \
  --continuity --no-wrap-response --deliver telegram \
  "Run the weekly-tech-digest skill on the raw weekly feed injected below."
```

## Configuration

`~/.hermes/scripts/weekly_feed_config.json` (start from [`config.example.json`](config.example.json)):

| Key | What it does |
|---|---|
| `reader_profile` | Free text: your role, stack and reading interests. The agent follows it. |
| `feeds` | Feed groups: `{"Group": {"Source": "feed URL"}}`. Each group becomes a section of the digest. Use `{"url": ..., "max": N}` to change one feed's item cap. |
| `per_feed` | Default number of items kept per feed (4). |
| `papers_max` | Top Hugging Face papers of the week (`0` disables). |
| `hn_min_points`, `hn_max` | Biggest Hacker News stories of the week (`hn_max: 0` disables). |
| `days` | Window, 7 by default. |

## Cost

One agent run per week. With a cheap model (e.g. DeepSeek V4 Flash on OpenRouter) that costs a few
cents a month.

## License

MIT

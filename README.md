# hermes-skills

Skills for [Hermes Agent](https://github.com/NousResearch/hermes-agent) (Nous Research), built and used daily on a personal setup.

## Skills

| Skill | What it does | Status |
|---|---|---|
| [daily-tech-briefing](skills/daily-tech-briefing) | Weekday tech alert: HN, Lobsters, GitHub, releases, AI labs, CVEs filtered into 5-7 bullets | beta |

## Install

```bash
hermes skills install mustosm/hermes-skills/skills/<skill-name>
```

Some skills ship a feed script and need a scheduled job: see each skill's `README.md`.

## Layout

```
skills/<skill-name>/
├── SKILL.md              # instructions loaded by the agent
├── README.md             # setup, cron command, sample output
├── scripts/              # helper scripts (stdlib only when possible)
└── config.example.json   # settings to customize
```

## License

MIT

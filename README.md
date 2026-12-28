# SurgeRulesFromCodex

Auto-maintained Surge rule lists.

## Files

- `AI.list`: AI-related domains, currently including Claude, Claude Code, OpenAI, Sora, Apple Intelligence, Copilot, Google AI services, Grok, Groq, Cursor, Perplexity, Windsurf, Zed, and more
- `apple.list`: Apple service domains
- `appletv.list` matches Apple TV video delivery and HLS playback playlists.
- `abema.list` contains the ABEMA subset of `Japan.list` for profiles with a separate route.
- `Japan.list` groups selected Japanese video, anime, sports, radio and music services.
- `jd.list`: JD.com mainland China domains
- `netflix.list`: Netflix domains
- `hbo_max.list`: Max / HBO Max domains
- `tik_tok.list`: TikTok international domains
- `microsoft.list`: Microsoft domains
- `scripts/update_ai_rules.py`: regenerates all rule list files
- `.github/workflows/update-ai-rules.yml`: runs the updater on schedule and pushes changes

## Current coverage

`AI.list` currently tracks a mix of live-fetched official sources and curated first-party baselines for commonly blocked international AI services.

Live-fetched sources currently include:

- `https://code.claude.com/docs/en/network-config`

Curated official or first-party baselines currently include services such as:

- Claude / Claude Code
- OpenAI / Sora
- Apple Intelligence / Siri
- Google AI Studio / Gemini / NotebookLM / Gemini API / DeepMind
- Microsoft Copilot / GitHub Copilot
- Grok / Groq / Cursor / Dify / OpenRouter / Perplexity / Poe / Windsurf / Zed

Additional list files currently track:

- Apple services in `apple.list`
- JD.com mainland China in `jd.list`
- Netflix in `netflix.list`
- Max / HBO Max in `hbo_max.list`
- TikTok international in `tik_tok.list`
- Microsoft in `microsoft.list`

The updater is intentionally structured so we can add more services later without replacing the existing file layout.

For most AI services, the repo intentionally keeps conservative first-party baselines because vendors rarely publish a clean public allowlist. OpenAI's Help Center uses Cloudflare bot challenges that block simple unattended fetches, while many other AI vendors publish product domains but not formal network requirement tables. Microsoft is generated from the official Microsoft 365 endpoint web service when available, with a curated fallback baseline.

## Japan List

The combined list covers ABEMA, TVer, Niconico, radiko, U-NEXT, Hulu Japan, FOD, WOWOW On Demand, TELASA, Lemino, d Anime Store, Bandai Channel, Rakuten TV Japan, NHK On Demand, J SPORTS On Demand, mora and RecoChoku.

Place these rules after dedicated service rules and before general proxy rules. The optional first rule routes ABEMA through the existing HKT group. Omit it to use the Japan policy for all services. Both lists share the same ABEMA definition.

```ini
RULE-SET,https://raw.githubusercontent.com/yanqi0402/SurgeRulesFromCodex/main/abema.list,BOIL_HKT-ProxyGroup,no-resolve,extended-matching
RULE-SET,https://raw.githubusercontent.com/yanqi0402/SurgeRulesFromCodex/main/Japan.list,Japan List,no-resolve,extended-matching
```

Add providers to `JAPAN_MEDIA` in `scripts/update_ai_rules.py` and regenerate the file. Use service-specific suffixes and exact hosts on shared networks. The STREAKS playback hosts can also serve other applications. This list leaves the rest of `.jp`, global CDNs, payment processors and DMM to the existing rules.

## Automation

The GitHub Actions workflow runs every day at 09:15 Asia/Shanghai time, which is `01:15 UTC`, and can also be triggered manually from the Actions tab.

When the upstream domains or curated baselines change, the workflow regenerates all list files and commits the update back to `main`.

For local scheduled runs outside GitHub Actions, `scripts/run_local_update_and_commit.py` refreshes both the parent Claude Code outputs and this repo's rule lists, then creates a commit only when:

- the subrepo is clean before the run
- only the publishable rule list files changed

This keeps unattended local automation from accidentally committing unrelated manual edits.

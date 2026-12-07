# Changelog

## 0.2.5 - 2026-12-07

- Skills: gads and gads-audit point the second opinion at paid-ads (Claude Ads, renamed in 3.0), `/paid-ads:ads audit google`, and describe it as deterministic scoring on 10 Tier-1 Google controls. The old claude-ads "80-check" wording no longer matched what installs, and the "when claude-ads is installed" condition could never be true after the rename, so the second opinion was silently skipped.

## 0.2.4 - 2026-10-26

- G37 compares the 30-day CPA with the tCPA in the same unit. windows.json carries CPA in the account currency and the target is in micros, so G37 printed a CPA of 0.00 and about 100 percent apart on every account; an audit regenerated now can read pass where it read warning.
- The brand SERP verdict in the leakage section reads the brand-serp.md table's verdict column, as the five mistakes already do. The notes under an all no-bid table no longer turn the verdict "mixed", which also sets the brand-negatives recommendation's confidence and drops its protect clause when nothing needs protecting. A file without a table still falls back to the word search.
- The deep pass's first read (the account time zone) fails with pull's one-line error and writes nothing, instead of a traceback.
- Help text for every misallocate and windows threshold flag.
- Skills: gads-audit quotes the leakage figures as labelled lines, never a table; gads-precheck says ceiling.md is written only with a workspace and that the currency defaults to it.
## 0.2.3 - 2026-10-26

- The bundled MCP definition moved from the root `.mcp.json` to `mcp/google-ads.json`, which plugin.json names. A root `.mcp.json` is also a project config for any session opened in the repository, in a worktree under it or in a folder below it. There the host loaded it as a plain `google-ads` server that never gets the plugin's `${user_config.*}` values, and suppressed the plugin's own server as a duplicate.
- leakage reports the search-term value coverage (term value over campaign value in the campaigns the true ROAS covers) and reads true new-customer ROAS as n/a under a 25 percent floor (`leakage.MIN_TERM_VALUE_COVERAGE`), instead of a 0.00x when the visible terms carry no value. The audit and the executive version state the coverage beside the ratio, or say the new-customer return cannot be read from the window.
- `gads audit` answers the library's five mistakes from the files (brand SERP check, landing pages, PMax classification, budget changes against the gate, feed score) and links the newest later readout as a Follow-up line, both of which the gads-audit skill already asked for.
- `gads audit` says the 30-day read is not available when windows.json lacks it (a pull under 60 days), instead of printing zeros.
- `gads normalise` writes or merges a minimal gads.json (the campaign window, source ui), so a UI-only workspace passes `gads validate` and reaches the calculators.
- `gads ceiling` takes its currency from the workspace when `--currency` is absent.
- Report wording: counts agree with their nouns ("1 keyword", "1 large list", "1 non-brand campaign"), control notes never nest brackets (G14, G43, G37), no line ends in a space, and the brand-negatives Impact line names the currency.
- Skills: gads-setup names the folder cause of a `${user_config...}` MCP error and the keys a UI-only gads.json still needs; gads-audit points at claude-ads for the second opinion; the gads contract's rules sit under Rules again.
## 0.2.2 - 2026-10-23

- Google Ads API v26: the deep pass reads the unified enhanced conversions setting (`enablement_setting`, `effective_enablement_setting`) in place of `enhanced_conversions_for_leads_enabled`, which v26 removed and which broke the `customer` query; the audit's G43 reads it and still reads the old flag in earlier deep passes.
- The API version is pinned to v26 instead of following the client default (`google-ads>=34`); gads.json and the deep manifest record the API and client versions and the audit names them.
- Developer tokens are optional, following Google's 2026-09-09 sunset: `gads auth` no longer prompts for one, the plugin config no longer asks for one, and pull's error text points at the Cloud project's access level instead of the API Center.
- The bundled Google Ads MCP is pinned to v0.0.5, which runs without a developer token.
## 0.2.1 - 2026-09-22

- Reviewed additions survive a rerun: `runs/<date>/audit-review.md` is the reviewer's file, merged by `gads audit` on every run. It carries recommendations to add (with the drafted title they follow), overrides that edit or drop a draft, per-campaign Job, Decision metric and Overlap lines, and caveats. `{rec:<title start>}` resolves to a recommendation's number after numbering, so cross-references never go stale. Reviewed recommendations carry a Reviewed line; the Caveats say how many were added and edited and name anything the merge could not place. audit.md is a build artefact from here on; edits go in the review file.
## 0.2.0 - 2026-09-22

- `gads audit` writes the audit report itself: `runs/<date>/audit.md` in the document layout, `audit.json`, and with `--executive` a two-page `audit-executive.md` for the client owner. It reads whatever the workspace holds (exports, the three calculator runs, the deep pass, the brand SERP check and reconciliation from this or the latest earlier run) and names every missing source; controls those sources would have decided read "no evidence". Recommendations are rule-drafted with all twelve fields and marked draft for the gads-audit skill to review. The 06 checklist walk names every control from the shipped reference.
- gads-audit runs `gads audit --executive` first and reviews the drafts instead of composing the report by hand.
## 0.1.5 - 2026-09-21

- gads-audit report shape is a document: a heading per section and per recommendation, one labelled fact per line with a blank line between, no bullets or tables in the body, and every cited file a clickable link that resolves (absolute `file://` for workspace files, GitHub URLs for references). The gads contract carries the same rule for every report the skills write.
## 0.1.4 - 2026-09-15

- `gads pull --deep` runs the settings deep pass after the exports (`--deep-only` runs it alone): 25 read-only queries written as one JSON file each under `raw/deep-<date>/` with a `manifest.json`, covering campaign settings and criteria, shared and ad-group negatives, ads with policy topics, assets, audiences and user lists, conversion goals, conversion actions with per-action volumes and a per-campaign per-action split, keyword quality components, landing pages, device and geo splits, and 28 days of change events. Enums are written by name. A query the API rejects writes `<name>.error.txt` and the pass carries on; the stdout line names every failure and the exit code is 1 when any query failed.
- gads-audit cites the deep pass files as evidence and writes the report one line per recommendation field, checklist control and sub-point.
- gads-audit's currency check can be settled from data: match a few cart orders against the values the account recorded by click date.
## 0.1.3 - 2026-09-06

- gads-audit 1.1 diagnoses a zero GA4 import by attribution (all-Direct purchases on a hosted checkout domain mean missing cross-domain measurement) and retires actions imported from dead properties.

## 0.1.2 - 2026-09-05

- gads-audit 1.1 reconciles against the attribution tool and the cart (counts, leads, value) and checks currency conversion in both directions when the account currency differs from the cart's.

## 0.1.1 - 2026-09-05

- `.mcp.json` pins google-ads-mcp to commit 88f0467b9e536c562941fa52a94dd02b193c8fa4 after the live smoke test.
- The gads skill cites the server's real tool names (customers_list_accessible_customers, search_search, metadata_get_resource_metadata).
- `gads pull` defaults to 180 days for campaigns and search terms alike; `--search-terms-days` now follows `--days` unless given. gads-manage keeps 70/70.
- The collapsed-form brand rule applies only to multi-word tokens and tokens of five or more characters, so a short acronym no longer matches inside unrelated words.
- Brand bidding is conditional: the gads contract carries the brand SERP check (organic rank one with no competitor ad means no bid), and audit, build, and manage cite `runs/<date>/brand-serp.md`.

## 0.1.0 - 2026-09-04

First build. Eight skills, the `/gads` router, eleven `bin/gads` subcommands with fixture tests, Google's official MCP bundled through `.mcp.json`, the claude.ai bundle generator. Read-only.

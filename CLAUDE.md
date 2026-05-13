# incept-timeback-plugin-pr

Claude Code plugin that loads the Timeback platform reference — teammates invoke `/timeback` before writing any Timeback API code. Prevents QTI/XML/rendering bugs across AP course builds. Self-improving via nightly regression tests.

## Status
- 🟢 Active; in review with Ilma
- Branch: `feat/read-api-references` (1 dirty file)
- GitHub: `triptikhetan-max/incept-timeback-plugin`

## Run

```bash
# Consumer side:
claude plugin add /path/to/timeback-plugin
# or
claude plugin add github:your-org/timeback-plugin
```

## Architecture

```
Claude Code plugin
   ↓ invoke /timeback skill
loads Timeback platform reference (QTI, OneRoster, content patterns)
   ↓
guides AI through correct API usage to prevent common bugs
```

Self-improving:
```
nightly agent
   ↓ regression tests against live Timeback APIs
   ↓
auto-updates reference docs
```

## Files to know

- `/timeback` skill — main reference
- QTI canonical patterns (MCQ v1.3.0, FRQ v1.4.0 from gold-standard prod refs)
- Read-side API references — OneRoster, EduBridge, PowerPath, QTI (current branch)
- Update patterns (GET-modify-PUT) — most common pitfall

## Patterns

- Always invoke `/timeback` BEFORE writing Timeback code (prevents days of debugging)
- Canonical patterns are versioned (v1.3.0 MCQ, v1.4.0 FRQ)
- Read-side env vars align with repo convention (per Ilma's P2 review)

## Don't

- Don't write Timeback API code without `/timeback` loaded — XML/QTI bugs are expensive
- Don't merge `feat/read-api-references` without Ilma's sign-off (in review)
- Don't change canonical patterns without bumping version

## Common asks → what to do

- "Add a new content type" → check existing canonical patterns, follow GET-modify-PUT
- "Why does my QTI break?" → run `/timeback` and check XHTML compliance section
- "What's PowerPath?" → see read-side API references on this branch
- "Difference vs `timeback-discovery`?" → THIS is the consumer plugin; that's the raw RE notes

## Skills to invoke

- `superpowers:requesting-code-review` before responding to Ilma
- `mcp-server-patterns` for plugin surface extensions

## Gotchas

- Self-improving nightly agent must be healthy — check its runs
- 401 handling in retry wrapper was Ilma's review point (fixed)
- Three Timeback projects — see `_STATE/_CANONICAL.md`

## See also

- `_STATE/timeback.md` — relationship to siblings
- `_STATE/_CANONICAL.md`
- Siblings: `timeback-discovery` (raw RE knowledge), `timeback-improvements` (upstream bug reports)

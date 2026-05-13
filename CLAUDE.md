# incept-timeback-plugin-pr

A Claude Code plugin that loads the **Timeback platform reference** — for creating, updating, and publishing educational content on Timeback. Prevents the XML, QTI, and rendering bugs that have cost days of debugging across AP course builds.

**Self-improving**: A nightly agent runs regression tests against live APIs and updates documentation automatically.

## Stack
- Claude Code plugin
- Python (server side for nightly tests)
- GitHub: `triptikhetan-max/incept-timeback-plugin`
- Current branch: `feat/read-api-references` (in Ilma review)

## How to install (consumer side)

```bash
claude plugin add /path/to/timeback-plugin
# or
claude plugin add github:your-org/timeback-plugin
```

## Skills the plugin provides

- `/timeback` — loads full Timeback platform reference. Invoke before writing ANY code that touches Timeback API.

Covers:
- QTI item creation (MCQ, FRQ, match, hotspot, gap-match, inline-choice)
- Course structure (OneRoster courses, components, resources, links)
- HTML sanitization for XHTML compliance
- Update patterns (GET-modify-PUT)
- Error diagnosis
- Math/formula notation
- S3 uploads

## Recent work

Currently on `feat/read-api-references` branch:
- Added read-side API references (OneRoster, EduBridge, PowerPath, QTI)
- Rewrote FRQ canonical pattern from post-grader-fix gold standard (v1.4.0)
- Rewrote MCQ canonical pattern from real production reference (v1.3.0)
- Fixes per Ilma review (401 handling, missing imports, env var alignment)

## Gotchas

- Different from `timeback-discovery` — that's the API reverse-engineering notes; THIS is the consumable plugin for teammates
- The "self-improving" nightly agent runs regression tests + updates docs — make sure that pipeline is healthy
- Currently 1 dirty file pending — review with Ilma's feedback before merging `feat/read-api-references`

## See also

- `_STATE/timeback.md` — relationship to `timeback-discovery` (reverse-engineering) and `timeback-improvements` (bug reports sent upstream)

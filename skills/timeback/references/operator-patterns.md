# Operator Patterns — What Guides Actually Ask

**Source:** Live observation of Alpha Schools Slack channels (`#btx-guides-and-academic`, `#nova-bastrop-guides`, `#guides-and-coaches-2hourlearning`) over Apr 14–25 2026, plus Tripti↔Desire Park DM (Apr 21) and the ECC dashboard pipeline (`/Volumes/T7 Shield/Work/Alpha/brain/`). Synthesizes the recurring operator questions any Timeback-backed dashboard should answer in <10 seconds.

This doc is meant to be loaded by Timeback plugins, dashboards, and DRI-routing tools. It documents the *queries* — the API + data joins that answer them are documented in `read-oneroster.md` / `read-edubridge.md` / `read-qti.md` / `read-powerpath.md`.

---

## 1. The 8 questions guides ask, ranked by frequency

| # | Question | Frequency | Detection rule |
|---|---|---|---|
| 1 | **"X is out of [Vocab/Language/Reading] Lessons"** | Every day, multi-kid | `subject_progress[s].pct_complete >= 95` ⇒ flag `out_of_content` per (student, subject) |
| 2 | **"X has 0 XP after N lessons"** (sync bug) | Multi-kid clusters | weekly_facts: `subjects[s].lessonsCompleted > 0 AND subjects[s].xpEarned == 0` |
| 3 | **"X failed Y test 8 times — deep dive"** (doom loop) | Daily | `assessmentResults`: ≥3 failed attempts on same `assessmentLineItem.sourcedId` w/in 30d |
| 4 | **"App freezing for X"** | Weekly | Not in API — capture as guide-annotation; rules-engine should accept user-supplied text |
| 5 | **"Score says 60% but X didn't miss anything"** | Occasional | Cross-check `assessmentResults.score` vs question-level correct count from QTI; flag if mismatch >10pts |
| 6 | **"Is X in the right app — Math Academy vs Incept?"** | Per-kid placement reviews | `placement.current_grade` vs `age_grade`: gap ≥3 grades ⇒ `placement_mismatch` (see `read-powerpath.md`) |
| 7 | **"Coaching call no-show — please check"** | Hourly during sessions | Not in Timeback — comes from coaching scheduler (Calendly + AlphaTest admin). 5-min SLA. |
| 8 | **"X has 80% accuracy but very little XP"** | Per-kid review | weekly_facts: `subjects[s].masteryGained` low while `accuracy` (from per-question grid) high → curriculum velocity issue |

---

## 2. Detection rules — code-ready

### 2.1 Out of content
```python
def out_of_content(subject_progress: dict) -> bool:
    pc = subject_progress.get("pct_complete")
    return pc is not None and pc >= 95.0
```
Surface as a chip on every student-row + a copy-to-clipboard DRI message:
> "@{dri_name} — {student} is out of assigned {subject} content (pct_complete={pc}%). Can you confirm next placement / unblock new content?"

### 2.2 Zero-XP-after-lessons (sync bug)
```python
def zero_xp_anomalies(weekly_facts: list[dict]) -> list[dict]:
    out = []
    for w in weekly_facts:
        if not w.get("ok") or not w.get("data"):
            continue
        for s in (w["data"].get("subjects") or []):
            lc = s.get("lessonsCompleted") or 0
            xp = s.get("xpEarned") or 0
            if lc > 0 and xp == 0:
                out.append({"week": w["week"], "subject": s["subject"], "lessons": lc, "xp": xp})
    return out
```
Confirmed Apr-14 2026 with Vigo / Theo / Abigail / Bash / Aster on **DreamUp Fast Math L1** (Slack #btx-guides-and-academic Apr 14 9:27 PM). Treat as Timeback ↔ DreamUp/Math sync delay; escalate to Alpha Central if persists >1 week.

### 2.3 Worst doom loop hero
```python
def worst_doom_loop(student_facts: dict) -> dict | None:
    best = None
    for sname, s in student_facts.get("subjects", {}).items():
        for dl in s.get("doom_loops", []):
            attempts = dl.get("attempts") or dl.get("fails") or 0
            if not best or attempts > best["attempts"]:
                names = dl.get("test_names") or []
                best = {
                    "subject": sname,
                    "test_name": names[0] if names else f"{sname} (unnamed)",
                    "attempts": attempts,
                    "evidence": dl.get("evidence", "")[:160],
                    "diagnosis": dl.get("diagnosis"),
                    "dri_email": s.get("dri_email"),
                }
    return best
```
Display as the first card in any student deep-dive. Guides repeatedly ask "deep dive into X's [subject]"; the dashboard should pre-render it.

### 2.4 Active-term enrollment filter
```python
def active_term_ids(academic_sessions: list[dict]) -> set[str]:
    today = date.today().isoformat()
    return {
        s["sourcedId"] for s in academic_sessions
        if s.get("status") == "active"
        and s.get("startDate", "")[:10] <= today <= s.get("endDate", "")[:10]
    }

def active_class_count(student_classes: list[dict], active_terms: set[str]) -> int:
    return sum(
        1 for c in student_classes
        if any(t.get("sourcedId") in active_terms for t in (c.get("terms") or []))
    )
```
**Surprise finding (Apr 25 2026):** across the Alpha Schools deployment, 52% of Miami student class enrollments belong to completed terms; Nova Bastrop 57%; GT 32%; BTX (separately pulled) ~0%. Always filter before computing "enrolled subjects".

---

## 3. DRI handoff template

When a kid hits an out-of-content or doom-loop verdict, generate a Slack-ready text matching the canonical pattern observed in the Tripti↔Desire Park DM (Apr 21 2026, 4:18 PM):

> "Message from the subject DRI: These kids are all eligible and should see tests on TimeBack already. If not, they can still access them directly from Literably. — Ethan Bale, Emma Schipper, Sarah Schipper, Emma Garcia-Lerma, C.J. Wright, Meka Hossaini-Joudrey, Gigi Gurrola, Rafaela Almanza, Leo Wright"

Programmatic generator:
```python
def dri_handoff_message(student_name: str, subject: str, dri_name: str, reason: str) -> str:
    return (
        f"@{dri_name} — {student_name} is {reason}. "
        f"Can you confirm next placement / unblock new content?"
    )
```

---

## 4. Operational signals NOT in the Timeback API

These come up frequently in Slack but have no Timeback endpoint — capture them via a guide-notes annotation slot per student:

- **"App freezing on start screen"** — FastMath start-screen freeze (BTX, observed Logan Campbell, Ramsey Levin, Apr 14 2026)
- **"Empty word list / lessons"** — Vocabloco showing no content for student despite enrollment (Nova Bastrop, Orion, Apr 16 2026)
- **"Score discrepancy"** — student reports correct answers but UI shows lower percent (Sarah Schipper, BTX, Apr 15 2026)
- **"Quiz button not working"** — Vocab quiz fails to launch (Zoey Peden, BTX, Apr 14 2026)
- **"Coaching call no-show"** — booked but didn't join; coach pings guide via #guides-and-coaches-2hourlearning (cross-campus, multiple times daily)

Recommend: dashboards should render a free-text textarea per student-DD that persists at minimum to localStorage, and ideally writes to a small backend (Notion DB / Airtable) so guide annotations don't disappear when the browser clears.

---

## 5. The recurring escalation chain

```
Guide observes issue
  → posts in #campus-guides-and-academic
    → if academic (placement / out-of-content / doom)
      → @ subject DRI (Bruna for BTX, Soaham for Nova, …)
        → DRI checks Timeback + AlphaTest admin
          → DRI replies w/ unblock or escalates to @ Alpha Central
    → if operational (app freeze / quiz broken)
      → @ campus DRI (Tripti for Orlando, …)
        → cross-posts to #guides-and-coaches-2hourlearning if cross-org
```

A dashboard that captures the "Guide observes issue" step (annotation) + auto-routes the right next step (mailto/Slack-ready text with the right DRI) collapses 4–6 hops into 2.

---

## 6. Checklist for a new operator console feature

- [ ] Does it answer one of the 8 questions in §1? If not, it's probably noise.
- [ ] Does the rule fire deterministically (no LLM)? Faster, cheaper, debuggable.
- [ ] Is the DRI / owner attached? Empty owner = no escalation.
- [ ] Does it offer a one-click action (mailto / copy / next view)? Reading without acting is half a tool.
- [ ] Does it gracefully empty-state? "Awaiting weekly check-in" beats blank.
- [ ] Does the data freshness stamp visible per card? Stale data masquerading as fresh is the #1 EWS failure mode.

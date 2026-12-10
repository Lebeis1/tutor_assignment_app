# LRC Tutor Matcher: Developer Guide

For someone who needs to maintain or extend the project. For installation and the input format, see `README.md`. For how staff use the tool, see `User_Guide.md`.

## 1. What the system does

A staff member uploads the LRC placement workbook (`.xlsx`). The server parses it into plain Python data, solves an exact assignment problem, and returns a results page. All editing then happens in the browser. When the user exports, the browser sends the edited draft back and the server turns it into an Excel file.

The server is stateless: nothing is stored between requests, there is no database, and an uploaded file is deleted as soon as it has been read.

```
 Browser                          Flask server
 -------                          ------------
 upload .xlsx  ───────────────►   app.py: /upload
                                    │ save to uploads/ under a random name
                                    ▼
                                  placement_service.run_placement(path)
                                    ├─ excel_handler   read the workbook
                                    ├─ _apply_locks    fix (locked) tutors
                                    ├─ link_groups     merge lecture+lab units
                                    │    └─ algorithm  exact matching
                                    └─ build rows, tutors, notices, stats
                                    │ delete the upload (finally block)
 results.html  ◄───────────────   render template with result["payload"] as JSON
   │ edit in JavaScript (drag and drop, undo)
   │
 Export  ─── JSON of current state ──►  app.py: /export
                                          exporter.validate_export_request
                                          exporter.build_workbook
 .xlsx download  ◄─────────────────────  send_file
```

## 2. Repository layout

| File | Role |
|---|---|
| `app.py` | Flask app: routes `/`, `/upload` (POST), `/export` (POST); upload limits and cleanup; optional password check |
| `placement_service.py` | The one function the web layer calls (`run_placement`). Coordinates parsing, locks, solving, and builds everything the page shows |
| `excel_handler.py` | Reads the workbook: classes and candidates, `(CAT)`/`(locked)` notes, canceled classes, `Tutors` sheet, Link Groups, meeting times |
| `algorithm.py` | The solvers and scoring rules |
| `link_groups.py` | Treats a lecture plus its labs as one unit for the matching, and splits the group if that gives a better result |
| `exporter.py` | Validates the export request and builds the Excel file |
| `templates/base.html`, `index.html` | Page frame and upload page |
| `templates/results.html` | The results page, including all browser-side editing code |
| `requirements.txt` | Pinned Python dependencies |
| `sample_data/` | An anonymized sample workbook |
| `docs/` | The project page (GitHub Pages) |
| `test_*.py` | Automated tests (see Section 7) |

## 3. Data model

### 3.1 Class records (output of `excel_handler.load_real_choices`)

Each class that has at least one tutor name becomes a dictionary:

```python
{
  "class_id": "PSY 300 E3L",          # subject + section
  "subject": "PSY 300",
  "section": "E3L",
  "tier_label": "Tier 1 EU",
  "tier_priority": 1,                  # from TIER_FILL_PRIORITY
  "candidates": [("Tutor A", 1), ("Tutor B", 3)],   # (name, choice rank 1-3)
  "cat_candidates": {"Tutor B"},       # wrote exactly "(CAT)"
  "locked_candidates": set(),          # wrote exactly "(locked)"
  "minutes": 150,                      # weekly meeting minutes, 0 if none/unreadable
  "meeting": "MW 01:30 PM - 02:45 PM",
  "link_group": "PSY 300 - A",         # or None
}
```

`excel_handler` also provides `load_tutor_info` (Max Classes and Seniority from the `Tutors` sheet), `find_canceled_class_ids` (struck-through cells, read with openpyxl formatting), `load_unstaffed_linked_classes` and `parse_weekly_minutes`.

Parsing details that are easy to break:

- The header row is found by searching for the last row containing both "1st Choice" and "2nd Choice".
- A note counts only if it is exactly `(CAT)` or `(locked)` (case-insensitive), other parenthetical notes are ignored.
- Names are canonicalized so small spelling or spacing differences map to one tutor.
- Weekly minutes come from the `Day(s)` and `Time` columns: day tokens `SU|TH|M|T|W|F|S`, a time range such as `01:30 PM - 02:45 PM`. `ARR` or blank means 0. An unreadable time becomes 0 and produces a notice.

### 3.2 What `run_placement` returns

A dictionary with keys `payload`, `rows`, `unfilled`, `tutors`, `unplaced_tutors`, `tier_summary`, `choice_counts`, `stats`, `tutor_sheet_loaded`, `notices`, `canceled` and `link_groups_used`. `payload` is the part serialized into the page (`classes`, `tutors`, `tier_order`, `canceled`, `max_minutes`, `warn_minutes`). Each row has the class, subject, section, tier, tutor, choice, cat flag, second tutor fields, `locked`, minutes, meeting text and the list of alternative tutors.

## 4. The matching

### 4.1 Rules, in order of importance

1. Locked tutors are placed first, exactly as the sheet says (handled in `placement_service._apply_locks`, before the solver).
2. Only a tutor's listed choices are candidates.
3. Higher tiers are filled first, a higher tier always beats a lower one.
4. Every tutor with at least one option gets at least one class.
5. Avoid `(CAT)` tutors in classes outside CAT Only.
6. Prefer higher preference scores (1st = 3, 2nd = 2, 3rd = 1).
7. Seniority (Lead 3, Returning 2, New 1) only breaks remaining ties.

Constraints: no tutor exceeds their Max Classes (default 2) or 12 weekly hours.

### 4.2 Scoring: lexicographic priorities as one number

An assignment solver maximizes a single total. To express a strict priority order, `algorithm.py` builds the weights from the bottom up. The weight of each level is one more than the largest total all lower levels could add up to. A higher level therefore always outweighs any combination of lower ones, the way the first letter decides alphabetical order. The weights grow with the size of the workbook (on the Fall 2026 data a top-tier class is worth about 2 trillion points and a preference point about 700, for reference), which is why the code works with exact integers and keeps weights below 2^53.

### 4.3 The fast solver

`_match_by_assignment` builds a cost matrix and calls `scipy.optimize.linear_sum_assignment`, which solves the assignment problem exactly (SciPy implements a variant of the Jonker–Volgenant algorithm). Two modelling tricks make the problem fit:

- **Slots:** a tutor with Max Classes *n* becomes *n* interchangeable columns, and only the first carries the "employ every tutor" bonus.
- **Dummy rows and columns:** allow a class to stay unfilled and a slot to stay unused without forcing a bad pairing.

### 4.4 The weekly-hours fallback

A 12-hour limit is a rule about *combinations* of classes, which a plain assignment cannot express. `match_real_choices_fast` therefore:

1. Solves with the fast solver first. Because the limit only removes options, if nobody is over it, that result is already optimal. This is the usual case on real data.
2. If someone is over the limit (`_minutes_over_limit`), calls `_match_with_limits`, which uses `scipy.optimize.milp` (HiGHS). It optimizes one priority level at a time, fixes each level's best value as a constraint, then optimizes the next. Weights cannot be used here because MILP solvers are accurate only to about six digits.

### 4.5 Other pieces of `algorithm.py`

- `_results_and_key` converts a solution into result rows and a comparison key (tier fills, employed tutors, and so on), so every solver can be compared on the same terms.
- `match_real_choices_bruteforce` tries every assignment. It exists **only for tests** and is far too slow for real data.
- `find_alternative_optimal_assignments` adds tiny random noise to the scores to find other assignments that are equally good on every rule. The results page shows these as "other equally good options".
- Constants: `DEFAULT_TUTOR_CAPACITY = 2`, `MAX_WEEKLY_MINUTES = 720`, `WARN_WEEKLY_MINUTES = 540`, `PREFERENCE_SCORES`, `SENIORITY_RANK`.

### 4.6 Link Groups (`link_groups.py`)

`describe_groups` finds groups and reports problems (for example a label used on only one class). `build_unit_classes` merges a group into one *unit* (the sizes and minutes are summed) so it counts as one class toward Max Classes. `solve_with_groups` solves with groups merged and tries splitting groups when that fills more classes or employs more tutors. `expand_results` turns the units back into one row per section.

### 4.7 `placement_service.run_placement`

In order: load classes, canceled classes and tutor info; apply locks (removing locked classes from the matching and reducing the locked tutors' capacity and hour budgets); solve with groups; merge the locked rows back in (up to two tutors per class); compute alternatives; and assemble rows, per-tutor loads and hours, tier summary, choice counts, notices, and the JSON payload. It also compares against an unlimited-hours solve to add a notice when the 12-hour limit left classes open.

## 5. Web layer

### 5.1 `app.py`

- `GET /` renders the upload page.
- `POST /upload` checks that a file was sent and ends in `.xlsx`, saves it under a random name in `uploads/`, calls `run_placement`, and deletes the file in a `finally` block. `ValueError` and `KeyError` from the parsers become a 400 page with a specific message, any other exception is logged and shown as a generic error.
- `POST /export` passes the JSON body to `exporter.validate_export_request`, then `build_workbook`.
- `MAX_CONTENT_LENGTH` is 10 MB (HTTP 413 page). `remove_stale_uploads()` deletes leftovers older than 5 minutes at startup and on each upload.
- **Password:** a `before_request` function `require_password` checks HTTP Basic credentials against the `APP_PASSWORD` environment variable. It is currently switched off by a `#` before its `@app.before_request` decorator. To re-enable, remove the `#` and set `APP_PASSWORD`. When running on Render (`RENDER` is set) with no password configured, the function blocks the whole app instead of leaving it open.

### 5.2 `exporter.py`

`validate_export_request` never trusts the browser's data: it checks the types, limits the rows (2000) and the length of every string, and keeps only the known fields. `build_workbook` writes the Assignments, By Tutor and Summary sheets with openpyxl. Cell values are always written as plain text so a name that starts with `=` cannot run as a formula.

### 5.3 `templates/results.html`

The server embeds `result.payload` in the page as JSON (`<script type="application/json" id="data">`), and everything afterwards happens in plain JavaScript:

- State is `{ assign, extra, tray }`: the main tutor per class, the second tutor per class, and the tray.
- Every change goes through `place(...)` or `toTray(...)`, which push a snapshot onto a history list, that is what makes Undo work. `normalize()` promotes the second tutor if the first is removed.
- Dragging uses Pointer Events. The drop target is worked out before the drag styling is removed, because the "+ add a 2nd tutor" zone is only visible while dragging.
- `loads()` recomputes each tutor's class count and weekly minutes after every change. This drives the amber/red hour warnings and the Needs attention tab.
- Text is inserted with `textContent` through a small `h()` helper, never as HTML, so tutor names cannot inject markup.
- The Export button sends the current state (assignments, second tutors, tray, tutor loads, canceled classes) to `/export`.

## 6. Configuration

| What | Where | Value |
|---|---|---|
| Tier fill priority | `excel_handler.TIER_FILL_PRIORITY` | Tier 1 and Tier 1 EU = 1, Tier 2 = 2, Tier 3 = 3, CAT Only = 4 |
| Tier display order | `placement_service.TIER_ORDER` | Tier 1, Tier 1 EU, Tier 2, Tier 3, CAT Only |
| Default Max Classes | `algorithm.DEFAULT_TUTOR_CAPACITY` (also `capacities.get(name, 2)` in `placement_service.py`) | 2 |
| Weekly hour limit / warning | `algorithm.MAX_WEEKLY_MINUTES`, `WARN_WEEKLY_MINUTES` (mirrored in `exporter.py`) | 12 h / 9 h |
| Preference points | `algorithm.PREFERENCE_SCORES` | 3 / 2 / 1 |
| Seniority ranks | `algorithm.SENIORITY_RANK` | Lead 3, Returning 2, New 1 |
| Upload size limit | `app.config["MAX_CONTENT_LENGTH"]` | 10 MB |
| Stale upload age | `app.STALE_UPLOAD_SECONDS` | 5 minutes |
| Export row limit | `exporter.MAX_ROWS` | 2000 |

If a limit is changed, change every place it appears in the table (the hour limits exist in both `algorithm.py` and `exporter.py`).

## 7. Running and testing

```bash
python -m venv venv
venv\Scripts\Activate.ps1          # Windows PowerShell; source venv/bin/activate elsewhere
pip install -r requirements.txt
python app.py                      # http://127.0.0.1:5000/
python algorithm.py path/to/workbook.xlsx    # run the matching without the web app
```

The test files live in the repository (not reproduced here). Tests are plain scripts, each printing a `PASS` line per check and raising `AssertionError` on a failure. Run them from the project folder (`python test_link_groups.py`, and so on. See the README for the current list). They cover:

- **Solver correctness:** the fast solver against the brute-force search on random small problems, with Link Groups, locked tutors and weekly-hour limits.
- **Parsing and behaviour:** canceled classes, `(locked)` handling, the hours limit and warnings.
- **Export:** the file layout, and rejection of malformed export requests.

When changing the rules, change the brute-force solver in the same way and run the comparison tests. They are what proves the fast solver still gives the optimal answer.

## 8. Deployment

The hosted app runs on Render as a Web Service connected to the `main` branch of the GitHub repository.

| Setting | Value |
|---|---|
| Build command | `pip install -r requirements.txt` |
| Start command | `gunicorn app:app --bind 0.0.0.0:$PORT --timeout 120` |
| Environment variable `PYTHON_VERSION` | `3.14` |
| Environment variable `APP_PASSWORD` | Only used if the password check is switched on |

- Every push to `main` redeploys automatically.
- The free plan sleeps when idle (the first request afterwards is slow) and runs one worker. The 120-second timeout leaves room for the hours-limit fallback on a slow instance.
- Nothing needs persistent storage. The app writes only to the temporary `uploads/` folder.
- The project page is a single `docs/index.html` served by GitHub Pages from the `main` branch's `/docs` folder.

## 9. Known limitations and ideas

- Overlapping meeting times for one tutor are not checked.
- Nothing is saved between sessions.
- The parser depends on the LRC's workbook layout (sheet names, header row, tier column). Another layout means changing `excel_handler.py`.
- A tutor who lists a class with an unreadable time counts 0 hours for it.
- Possible next steps: a blank workbook template, a check for overlapping meeting times, and saved sessions.
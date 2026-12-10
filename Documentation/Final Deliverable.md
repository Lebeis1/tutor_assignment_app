# LRC Tutor Matcher: Final Deliverable

**Name:** Andre Bortoloto Lebeis  
**Course:** COMP 499 (Capstone), Software track  
**Date:** December 9, 2026

## 1. Summary

LRC Tutor Matcher is a web application for the Learning Resource Center (LRC) at CSU Channel Islands. Each semester the LRC assigns its tutors to classes by hand from a large Excel workbook in which tutors list the classes they want under three choice levels (1st, 2nd and 3rd choice), with many classes at each level. The application reads that workbook, finds the best assignment under the LRC's rules with an exact matching algorithm, and shows a draft that staff review, edit by dragging tutors between classes, and export back to Excel.

The core workflow in the MVP plan (upload, run, view, export) is complete and live online. The project went beyond the plan in several places (Section 3.3) and departed from it in a few others, all explained in Section 4.

## 2. Links

| Item | Location |
|---|---|
| Live application | https://lrc-tutor-placement.onrender.com (the first visit can take up to a minute while the free host wakes up) |
| Source code | https://github.com/Lebeis1/tutor_assignment_app |
| Project page | https://lebeis1.github.io/tutor_assignment_app/ |
| Anonymized sample workbook | `sample_data/lrc_sample_workbook.xlsx` in the repository |

To verify the deliverable: download the sample workbook, open the live application, upload the workbook, drag a tutor to another class, and press *Export to Excel*.

## 3. Deliverable compared with the MVP plan

### 3.1 Core deliverables

| MVP deliverable | Status | Notes |
|---|---|---|
| Excel input | Met | Reads the real LRC workbook (`Choices Round 1` sheet, optional `Tutors` sheet and `Link Group` column). The input format is richer than the plan assumed; see Section 4, item 1. |
| Assignment algorithm | Met, with a changed objective | Exact matching (SciPy). It follows the LRC's priority order rather than maximizing preference alone; see Section 4, item 1. |
| Web application (Flask) | Met | Upload, results and export routes, deployed on Render. |
| File upload interface | Met | `.xlsx` only, 10 MB limit, clear error messages. |
| Algorithm execution without the command line | Met | Running happens automatically on upload. |
| Results display | Met | By class, By tutor and Needs attention views, with summary cards and tier-fill badges. |
| Results export | Met | Excel file with Assignments, By Tutor and Summary sheets; includes the user's manual edits. |
| Testing and refinement | Met | Automated tests plus runs on the real workbook; see Section 6. |

### 3.2 Optional deliverables

| Optional deliverable | Status | Notes |
|---|---|---|
| Input validation and error messages | Partly done | Unsupported or oversized files, a missing `Choices Round 1` sheet, invalid values on the `Tutors` sheet, unreadable meeting times, and suspicious Link Group labels each produce a specific message or notice. It does not check every possible blank or duplicate. |
| Downloadable Excel template | Not done | Replaced by an anonymized sample workbook in the repository, which shows the expected layout but is not a blank template. |
| Assignment summary | Done | Counts of classes filled, tutors placed, first/second/third-choice placements, and fill per tier. |
| Manual assignment adjustment | Done | Drag and drop, a tray, one-click switching from a per-class tutor list, a second tutor per class, Undo and Reset. |
| Save and reopen results | Not done | See Section 4, item 4. |

### 3.3 Additions beyond the plan

These came from the real workbook and from conversations about how the LRC actually works:

- **Canvas Attached (CAT) notes:** a tutor marked `(CAT)` is avoided outside CAT Only classes.
- **Locked tutors:** a tutor marked `(locked)` is fixed to that class.
- **Priority tiers** (Tier 1, Tier 1 EU, Tier 2, Tier 3, CAT Only), where a higher tier always wins.
- **Per-tutor Max Classes and seniority** from the `Tutors` sheet (seniority only breaks ties).
- **Weekly-hours limit:** no tutor is placed over 12 hours a week in classes; staff see a warning above 9 hours. Meeting days and times are parsed from the workbook.
- **Link Groups:** a lecture and its labs count as one class toward a tutor's limit, but remain separate rows.
- **Canceled classes:** struck-through classes in Excel are skipped.
- **Per-class tutor list:** clicking a class name shows everyone who listed it, with their weekly hours.

## 4. Deviations from the plan, with explanations

1. **The algorithm's objective changed.** The MVP said to maximize overall preference satisfaction, and the original design assumed one class per tutor. The real workbook is organized by class, allows several classes per tutor, and carries LRC rules about which classes must be filled first. I redesigned the input schema and scoring in September (reported in Progress Report 1). The final algorithm fills the highest-priority classes first, then makes sure every tutor has a class, then avoids CAT placements, and only then maximizes preference points (1st choice = 3, 2nd = 2, 3rd = 1). Preferences still matter but rank fourth. This is the order the LRC's rules require, and it is why about a third of placements in the Fall 2026 test are third choices.
2. **Output was later than planned inside Milestone 3.** Progress Report 1 recorded Excel export as not started. It was finished before the Oct. 30 date.
3. **Hosting slipped three days.** Progress Report 2 targeted Nov. 13; the app was live on Nov. 16. GitHub-to-Render connection had to be set up.
4. **Two optional items were not built.** The Excel template and saved sessions were dropped on purpose. The LRC makes one draft per term from a workbook it already has, and the app deliberately stores nothing after a run, so saving sessions would add storage and privacy concerns for little benefit.
5. **Password protection was added, then turned off.** The hosted app originally required a password so that only LRC staff could use it, since it processes tutor names and runs on a small free-tier service. It is disabled so that the project page can link to a working demo. The code is still in `app.py` and can be re-enabled by uncommenting one line (see the Developer Guide).
6. **Testing.** Testing consisted of automated tests, runs on the real workbook, and manual use of the interface. A structured usability test with LRC staff was not carried out.
7. **The Capstone Showcase did not take place** because the department cancelled it due to flooding. The poster and the project page were completed.

## 5. Milestones: planned and actual

| No. | Milestone | Planned | Actual |
|---:|---|:---:|---|
| 1 | Research and design the algorithm | Sep. 25 | Done; redesigned for the real workbook (Section 4, item 1) |
| 2 | Core algorithm in Python | Oct. 16 | Done |
| 3 | Excel input and output | Oct. 30 | Done before the date |
| 4 | Flask interface | Nov. 13 | Done ahead of schedule |
| 5 | Integrate algorithm and interface | Nov. 20 | Done ahead of schedule |
| 6 | Test, debug and refine | Dec. 4 | Done; hosted Nov. 16 (target Nov. 13) |
| Final | Documentation and submission | Dec. 9 | This submission |

## 6. Evidence that it works

Results on the Fall 2026 placement workbook (run on an anonymized copy):

- 72 of 82 classes with tutor names are filled, including all 63 Tier 1 (26), Tier 1 EU (3) and Tier 2 (34) classes. The 10 open classes are 4 Tier 3 classes and all 6 CAT Only classes (Tier 3: 9 of 13 filled), and they are flagged for staff.
- A draft is produced in a few seconds.
- No tutor is over the 12-hour weekly limit (the highest is 11.2 hours); three tutors above 9 hours are flagged.
- First/second/third-choice placements: 29 / 18 / 25.

## 7. Documentation

| Document | Audience | Contents |
|---|---|---|
| `README.md` | Everyone | What the app is, setup, running it, input format, rules, tests, project structure |
| `User_Guide.md` | LRC staff | How to prepare the workbook, read the draft, edit it and export it; troubleshooting |
| `Developer_Guide.md` | Future developers | Architecture, module-by-module walkthrough, configuration, tests, deployment, design decisions, limitations |

## 8. Known limitations and future work

- Overlapping class times for the same tutor are not checked.
- Nothing is saved between sessions; a draft that is not exported is lost when the page closes.
- The input format is specific to the LRC's workbook. A different layout needs changes in `excel_handler.py`.
- The hosted app runs on a free plan: it sleeps when idle and serves one request at a time.
- Possible next steps: a blank workbook template, a usability test with LRC staff, and checking for overlapping meeting times.
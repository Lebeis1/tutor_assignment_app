# LRC Tutor Matcher: User Guide

For LRC staff who place tutors into classes. No programming knowledge is needed.

**What the tool does:** you upload the placement workbook, and it produces a draft assignment of tutors to classes. You review the draft, change anything you disagree with, and download the result as an Excel file.

**Where to find it:** https://lrc-tutor-placement.onrender.com. The first visit can take up to a minute to load.

## 1. Before you upload: preparing the workbook

The tool reads the same placement workbook the LRC already uses.

### Required: the `Choices Round 1` sheet

The sheet must have exactly this name. It has one row per class. The tool finds the header row by looking for a row that contains both "1st Choice" and "2nd Choice". These columns are used:

| Column | What goes in it |
|---|---|
| First column | The class's tier: Tier 1, Tier 1 EU, Tier 2, Tier 3 or CAT Only |
| `1st Choice`, `2nd Choice`, `3rd Choice` | Tutor names. Several tutors may share a cell, separated by commas |
| `Subject`, `Section` | Together identify the class, for example `PSY 300` and `E3L` |
| `Day(s)`, `Time` | When the class meets, for example `MW` and `01:30 PM - 02:45 PM`. Used to count weekly hours |
| `Link Group` (optional) | A label that ties a lecture and its lab(s) together |

All other columns (instructor, building and so on) are ignored. Classes with no tutor names in any choice column are left out, because nobody can fill them.

### Optional: the `Tutors` sheet

One row per tutor, with these columns:

| Tutor Name | Seniority | Max Classes |
|---|---|---|

- **Seniority** must be `Lead`, `Returning` or `New`. It is only used to break ties between otherwise equal options.
- **Max Classes** is a whole number of 1 or more. If left blank, the tool uses 2.
- Not every tutor needs to be listed. A tutor who is missing from this sheet gets the default (Max Classes 2, no seniority).
- A name here that matches nobody on the choices sheet is silently ignored. Names are matched without regard to capitalization, so spelling mistakes mean the row is ignored too.
- If a Seniority or Max Classes value is invalid, the tool stops and tells you which tutor and what is wrong.

### Notes next to a tutor's name

Write these in the choice cell, in parentheses, right after the name:

| Note | What it does |
|---|---|
| `(locked)` | The tutor is placed in this class no matter who else listed it |
| `(CAT)` | The tutor is Canvas-attached only for this class; the tool avoids using them in a class outside the CAT Only tier when another tutor can take it |

Capitalization does not matter, but the note must be exactly `(locked)` or `(CAT)`. Anything else in parentheses, such as `(possibly locked)`, is ignored. Do not write extra words outside the parentheses: `Ann Lee CAT` would be read as a different person.

### Other things the tool understands

- **Canceled classes:** if a class's Subject or Section is struck through in Excel, the class is skipped and counted as canceled.
- **Lecture and lab together:** give them the same label in the `Link Group` column, for example `PSY 300 - A` (but could be anything as long as they are spelled the same way). A linked group counts as one class toward a tutor's Max Classes, but each section still appears as its own row.
- **Arranged or online classes:** a class with days `ARR` or no meeting time counts as 0 hours a week.

## 2. Uploading

1. Open the tool and click to choose your `.xlsx` file. Only `.xlsx` files up to 10 MB are accepted.
2. Press upload. The draft appears in a few seconds.

The tool does not keep your file. It is read, used once, and deleted straight away.

## 3. Reading the draft

**Summary cards at the top** show how many classes have a tutor, how many tutors have a class, how many warnings there are, how many placements are Canvas-attached, and how many classes are left open. A line below says how many placements are tutors' first, second and third choices.

**Notices** list things worth checking in the file, for example a Link Group label used on only one class (possibly a typo), or classes whose meeting time could not be read.

**Tier badges** show how many classes are filled in each tier. Higher tiers are filled first.

There are three tabs:

- **By class:** every class with its assigned tutor and which choice that was for the tutor. Use the filter box to search by class or tutor, or tick *Show only open classes*.
- **By tutor:** each tutor's classes, class count against their maximum, and weekly hours. It is read-only; make changes on By class.
- **Needs attention:** open classes and warnings in one place.

### Warnings

| What you see | Meaning |
|---|---|
| A tutor's hours in **amber** | The tutor has more than 9 hours a week in classes |
| A tutor's hours in **red** | More than 12 hours a week. The tool never does this itself; it can happen after manual changes or locks |
| A class marked **open** | Nobody could fill it, usually because every tutor who listed it already has their maximum number of classes |
| A 🔒 next to a name | The workbook locked that tutor to this class |
| A warning on a class | The tutor is a risky fit, for example they did not list this class or it goes over their Max Classes |

## 4. Editing the draft

Any change is allowed. Risky ones show a warning instead of being blocked.

- **Move a tutor:** drag their name onto another class. If that class already has a tutor, the tutor there is replaced and goes to the tray.
- **Set a tutor aside:** drop the name in the tray at the bottom of the page. You can also click a name in the tray and then click a class.
- **Add a second tutor to a class:** while dragging, a dashed "+ add a 2nd tutor" spot appears next to the current tutor. Drop the name there.
- **See everyone who listed a class:** click the class name. You get a list with each tutor's choice rank, other classes and weekly hours now and with this class added.
- **Switch tutors in one click:** from that list, press *Replace Tutor* or *Add as 2nd tutor* on any tutor.
- **Undo** (Ctrl - Z) reverses the last change, and **Reset to draft** returns everything to the original result. The page warns you before you leave with unsaved changes.

## 5. Exporting

Press **Export to Excel**. The downloaded file contains exactly what is on your screen, including your edits:

- **Assignments:** each class (course and section in separate columns), tier, assigned tutor and their choice, any second tutor, and a "Changed By You" column.
- **By Tutor:** each tutor's classes, class count, maximum and weekly hours (amber over 9, red over 12).
- **Summary:** totals, the names left in the tray, and the canceled classes that were skipped.

## 6. How the draft is chosen

The tool finds the best assignment under these rules, in this order of importance:

1. Locked tutors go exactly where the workbook says.
2. Only classes a tutor listed are used.
3. Higher tiers are filled first, and a higher tier always wins over a lower one.
4. As many tutors as possible get at least one class.
5. Placements marked `(CAT)` outside CAT Only classes are avoided.
6. Tutors' preferences count (a first choice is worth more than a second, and a second more than a third).
7. Seniority only breaks remaining ties.

No tutor gets more than their Max Classes or more than 12 hours a week in classes. Because filling classes comes before preferences, some tutors will get a third choice.

## 7. Troubleshooting

| Message or problem | What to do |
|---|---|
| "Only .xlsx files are accepted." | Save the workbook as an Excel `.xlsx` file and try again |
| "Please select an Excel file." | Choose a file before pressing upload |
| "The uploaded file is too large." | Files over 10 MB are rejected. Remove unneeded sheets or images and try again |
| The `Choices Round 1` sheet is missing | Check the sheet name spelling; it must match exactly |
| A message about the `Tutors` sheet | The message names the tutor and the problem: an unknown name, a Seniority other than Lead/Returning/New, or a Max Classes that is not a whole number of 1 or more |
| "Something went wrong while reading or matching that file" | The file may not be the placement workbook, or may be damaged. Check that it has a `Choices Round 1` sheet |
| A notice about meeting times | The listed classes have a time the tool could not read. They count as 0 hours, so check them by hand |
| A notice about a Link Group used once | Check that the label is spelled the same on every class that belongs together |
| The page is slow on first load | The free host sleeps when idle. Wait up to a minute and it will load |

## 8. Questions

**Does the tool store tutor information?** No. The uploaded file is deleted straight after the draft is made, and nothing is kept between visits. If you close the page without exporting, the draft is gone.

**Can I trust the draft?** It is the best assignment under the rules above, but it is only a draft. It does not know about things the workbook cannot say, so review it before using it.

**Why is a tutor who listed a class not placed there?** Another class with a higher tier needed them, they were already at their maximum number of classes or hours, or another tutor made the overall result better. Click the class name to see who listed it.
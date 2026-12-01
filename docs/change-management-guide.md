# Change Management Checklist — Starter Guide

A starter guide to the change management steps a small IT team
works through before, during, and after a change to a live
system: record the request, assess the impact and the risk, get
approval, carry out the change in an agreed window, and review
it afterwards. This guide explains the shape of the work and
the checks to run. All examples are fictional samples for
learning. This template does not describe any real
organisation, real systems, or production use.

## What a change management checklist is for

An unplanned change is the most common way a small office
breaks its own systems: a setting changed on a Friday with no
record, a server patched without telling anyone, a change with
no way back when it goes wrong. The checklist keeps one row
per step so the five kinds of failure — a change nobody asked
for, a change nobody assessed, a change nobody approved, a
change nobody told users about, and a change nobody reviewed —
are visible before they become an incident. The script in this
repo, `scripts/change-summary.py`, is a starter example of how
to read that checklist: it prints the counts by status and by
category, the completion percentage, the overdue steps, the
steps due within 14 and 30 days, and the high-priority steps
that are not done yet.

## The checklist shape

The script expects a CSV with these columns:

| Column | Meaning | Example (fictional) |
|--------|---------|---------------------|
| check_id | A short stable id, C01, C02, ... | C03 |
| change | The step, in plain words | Assess the risk and write a back-out plan |
| category | Request, Assessment, Approval, Implementation, or Review | Assessment |
| priority | High, Medium, or Low | High |
| status | Done, In progress, Not started, or Not applicable | In progress |
| owner | Who is responsible (sample names only) | Sample owner - IT lead |
| due_date | When it should be done, YYYY-MM-DD | 2026-11-25 |
| note | A short human note (optional) | Sample item - back-out must be tested not assumed |

Keep the shape fixed: same column names, same order, one row
per step, unique check ids, and only the four exact status
values and three exact priority values — the script rejects
anything else so a typo cannot silently become a "Done" step.

## The five categories

1. **Request** — the change starts here: a written request
   with a business reason and a request number. In the sample,
   recording the request (C01) is done. No request number, no
   work — an undocumented change cannot be reviewed later.
2. **Assessment** — what the change touches and what could go
   wrong: the impact on services and users, the risk, and a
   back-out plan. In the sample, the impact assessment (C02)
   is done and the risk assessment with the back-out plan
   (C03) is in progress. A back-out plan that was never tested
   is a hope, not a plan.
3. **Approval** — who said yes: approval from the change
   advisory board for normal changes, or the fast-track path
   for emergencies. In the sample, board approval (C04) is in
   progress and the audit-trail check (C14) is not started.
   Every change must leave a record, even an emergency one.
4. **Implementation** — doing the change: schedule it in an
   agreed window, tell affected users first, take a backup or
   snapshot, then carry out the written steps in order. In the
   sample, scheduling (C05) and carrying out the change (C08)
   are done, telling users (C06) is in progress, and the
   backup (C07) and the document update (C13) are not started.
5. **Review** — after the change: test the service the way
   users actually use it, confirm the back-out plan still
   works, close the record with what actually happened, and
   review failed changes at the next team meeting. In the
   sample, closing the record (C11) and reviewing failed
   changes (C12) are done, testing (C09) is in progress, and
   confirming the back-out plan (C10) is not started.

## The four statuses

1. **Done** — the step is finished and verified, not just
   written down. Re-check it on the next review: settings
   drift and documents age.
2. **In progress** — started but not finished. In the sample,
   the risk assessment (C03) is in progress: the back-out plan
   is being written and must be tested before the change goes
   ahead.
3. **Not started** — still to do. High-priority items in this
   state are the first work in the list, in due-date order.
4. **Not applicable** — the step does not apply to this change.
   Use it sparingly and write why in the note column;
   "Not applicable" with no reason is a step that was skipped,
   not a step that was decided.

## Working the list

1. **Copy the sample CSV** and replace the sample rows with
   your own change steps for your own systems. Never put real
   system names, real server names, or credentials in the
   file.
2. **Run the script** to see where the list stands:
   `python3 scripts/change-summary.py change-management-checklist.csv`
   Add `--as-of YYYY-MM-DD` to check the due dates from a
   different reference date.
3. **Do the high-priority open steps first.** The script lists
   them separately, in due-date order. In the sample, four
   high-priority steps are still open: the risk assessment and
   back-out plan (C03), the backup or snapshot (C07), board
   approval (C04), and testing after the change (C09).
4. **Clear the overdue list.** Any step past its due date and
   not done is a finding. Either do it, or move the date with
   a written reason — never just delete the row.
5. **Review monthly.** Systems change fast: people join and
   leave, vendors change, new risks appear. Re-run the script
   each month and add or retire rows as the steps change.

## Checks that catch real mistakes

- **Status spelling.** Only `Done`, `In progress`,
  `Not started`, and `Not applicable` are accepted. The script
  stops on anything else, so a typo like "done" or "In
  Progress" is caught instead of silently counted as nothing.
- **Check ids must be unique.** The script stops on a
  duplicate id, so two rows can never be confused for one.
- **Dates must be real dates.** The due date must be a valid
  `YYYY-MM-DD` date. The script stops on anything else, so a
  mistyped month cannot hide a deadline.
- **Two cuts must agree.** The counts by status must add up
  to the same total as the number of rows. In the sample data:
  Done 6 + In progress 4 + Not started 4 + Not applicable 0
  = 14, and there are 14 rows. If the two disagree, a row is
  miscategorised or missing.
- **Verify, do not assume.** Open the change log and confirm
  each step: the request record, the approval, the backup, the
  test result. A tick in a checklist is not a test.

## What this template does not do

- It does not change any system setting — it only tracks the
  steps. Every change is done by hand, in your own systems, by
  someone with the right access.
- It does not store passwords, credentials, or API keys. Those
  belong in your organisation's own secure store, never in a
  repo.
- It does not prove a change is safe. A checklist helps the
  team follow the steps; it does not stop a bad change that
  was approved without a real assessment.

## Sample / Demo notice

All steps, dates, and owners in this repo are fictional
samples for learning. The diagram in `docs/diagram.png` is a
locally generated illustration labelled "Sample / Demo" — it is
not a screenshot of a real system, and this template does not
claim any production use.

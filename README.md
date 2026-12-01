# Change Management Checklist

A starter learning template for working through the change
management steps a small IT team should follow before, during,
and after a change to a live system: record the request, assess
impact and risk, get approval, carry out the change in an
agreed window, and review it afterwards. It comes with a starter
script that summarises the checklist and flags the steps that
need attention. It is a learning template with fictional sample
data only. It is not a production tool, it makes no claim about
any real organisation, and it contains no real company data and
no invented metrics.

## What it is

- `docs/change-management-guide.md` — the guide: what a change
  management checklist is for, the five categories, the four
  statuses, how to work the list, and the checks that catch
  real mistakes.
- `change-management-checklist.csv` — a small fictional sample
  checklist: 14 made-up steps across five categories, so you
  can run the script and see the shape of the output.
- `scripts/change-summary.py` — a starter Python script that
  reads a CSV in the sample shape and prints the counts by
  status and by category, the completion percentage, the
  overdue steps, the steps due within 14 and 30 days, and the
  high-priority steps that are not done yet. Labelled a starter
  learning template; it is not a production tool.

## How to use

1. Read `docs/change-management-guide.md` first — it explains
   the categories and how to work the list in order.
2. Run the script on the sample data:

```bash
python3 scripts/change-summary.py change-management-checklist.csv --as-of 2026-11-19
```

3. Copy the sample CSV, replace the sample rows with your own
   change steps for your own systems, and re-run the script to
   see your own overdue and upcoming steps. Never put real
   system names, real server names, or credentials in the
   file.
4. Do the high-priority open steps first, in due-date order —
   and clear the overdue list before it grows.

## What the sample output looks like

Running the script on the sample file, with the reference date
2026-11-19, gives, for the 14 fictional steps:

- By status: Done 6, In progress 4, Not started 4
- Done: 6 of 14 applicable steps (43%)
- By category: Implementation 5, Review 4, Assessment 2,
  Approval 2, Request 1
- Overdue: none
- Due within 14 days: C06 — Notify affected users before the
  change (2026-11-24, in 5 days, Medium), C03 — Assess the
  risk and write a back-out plan (2026-11-25, in 6 days,
  High), C07 — Take a backup or snapshot before starting
  (2026-11-26, in 7 days, High), C04 — Get approval from the
  change advisory board (2026-11-27, in 8 days, High), C09 —
  Test the service after the change (2026-11-28, in 9 days,
  High), C10 — Confirm the back-out plan still works
  (2026-12-02, in 13 days, Medium)
- Due within 30 days adds: C13 — Update the service documents
  after a change (2026-12-08, in 19 days, Low), C14 — Check
  the change log against the audit trail (2026-12-12, in 23
  days, Medium)
- High priority and not done yet: C03 (due 2026-11-25, In
  progress), C07 (due 2026-11-26, Not started), C04 (due
  2026-11-27, In progress), C09 (due 2026-11-28, In progress)

Those numbers come from the fictional sample rows in the CSV,
not from any real organisation. Recount them yourself with the
script — that is the point of the exercise.

## Sample / Demo notice

All steps, dates, and owners in this repo are fictional
samples for learning. The diagram in `docs/diagram.png` is a
locally generated illustration labelled "Sample / Demo" — it is
not a screenshot of a real system, and this template does not
claim any production use.

## License

MIT — see `LICENSE`.

# ShiftTracker

ShiftTracker is a static, serverless team roster dashboard for viewing daily and monthly schedules. It runs in the browser with HTML, CSS, vanilla JavaScript, Tailwind CSS, and JSON roster files. It requires no backend or build step.

## Features

- **Daily roster:** Shows each shift in its own color-coded card and places the selected member’s shift first. Cards summarize the on-shift, WFO, WFH, Pune, and Noida counts when the source roster includes the relevant tags.
- **Monthly roster:** Switch between a selected member’s calendar and the team’s shiftwise schedule. Shiftwise mode shows one selectable shift at a time and defaults to the selected member’s most common shift for the month.
- **Monthly HOTO schedule:** Select one shift at a time; it defaults to the selected team member’s most common shift for the month. Each date is assigned to an engineer rostered to work that shift (WFO or WFH), balancing HOTO counts across eligible engineers. Monthly totals for the selected shift are shown below the calendar.
- **Daily shiftwise totals:** The team table includes per-day totals for on-shift members, Pune, Noida, WFH, and WFO. The selected member’s row is highlighted.
- **Status summaries:** The individual monthly view shows counts for statuses such as WFO, WFH, WO, FH, leave, holidays, and CO. Monthly views also show WFO percentage and the number of WFO days that could be taken as leave while retaining a 60% target.
- **Responsive layout:** The header controls fit on one row on mobile. The monthly calendar adapts to smaller screens; the shiftwise table can be scrolled horizontally to reach every date.
- **Light and dark themes:** The initial theme follows the device preference. The theme button switches themes, and the choice is saved in the current browser.
- **Roster cleanup and sorting:** Names are normalized (including removal of `(Self Commute)`), and shift groups are ordered chronologically, followed by non-working statuses.
- **Month caching:** Once loaded, a month’s JSON data is cached in memory for the current page session.

Pune/Noida counts rely on city tags in the roster data. When tags are missing, the dashboard indicates that city counts are unavailable or incomplete.

## Repository structure

Roster JSON files are stored by year and named with the first three letters of the month:

```text
shift-dashboard/
├── index.html
├── styles.css
├── assets/fonts/
├── README.md
├── 2026/
│   ├── Aug.json
│   ├── Sep.json
│   ├── Oct.json
│   ├── Nov.json
│   └── Dec.json
└── 2027/
    └── Jan.json
```

Add future months to the matching year folder, for example `2027/Jan.json`. The dashboard uses the selected date or month to fetch the matching file.

## Run locally

Serve the repository over HTTP so the browser can fetch the JSON files:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/) in a browser. Opening `index.html` directly as a `file://` URL may prevent roster data from loading.

## Roster JSON format

Each date is a `YYYY-MM-DD` key. Its value maps shift/status names to arrays of team members:

```json
{
  "2026-11-01": {
    "6 AM - 3 PM IST": [
      "Yash Chauhan | WFO | Noida",
      "Example Teammate | WFH | Pune"
    ],
    "WO": [
      "Another Teammate | Pune"
    ]
  }
}
```

Use `WFO` or `WFH` to identify work location and `Pune` or `Noida` to identify office city. Keep city tags on non-working assignments too when known. The dashboard recognizes statuses such as `WO`, `Leave`, `CO`, `FH`/`F H`, and `Holiday`.

Use the exact shift keys `6 AM - 3 PM IST`, `2 PM - 11 PM IST`, and `10 PM - 7 AM IST`. Each person should appear only once per date. The WFO percentage is `WFO / (WFO + WFH) × 100`. The leave allowance assumes each leave day replaces a WFO day and removes it from both the numerator and denominator. At least one working day must remain. Missing work-location tags on working shifts make the allowance unavailable.

## Monthly roster update workflow

1. Open the `Roster` sheet in the new Excel workbook and identify the row containing the schedule dates.
2. Convert each employee’s daily assignment into the JSON structure above. Exclude totals and constraint rows.
3. Format each date as `YYYY-MM-DD`, include the correct shift/status, and preserve WFO/WFH and Pune/Noida tags where available.
4. Save the JSON file as `<Mon>.json`, such as `Dec.json`, under the correct year folder.
5. Serve or deploy the updated repository. Select a date in that month to load the new roster.

## GPT prompt for any month

Copy the prompt below into a GPT model and attach or paste the roster for the month. Replace the month and year first. Share employee data only with a model service approved by your organization.

```text
Convert the attached or pasted team roster into a JSON file for ShiftTracker.

Month and year: [MONTH YEAR]
Source roster: [ATTACH OR PASTE THE ROSTER]

Read the roster's date headers and employee rows. Ignore totals, formulas,
headings and notes that are not employee assignments. Preserve the actual
schedule, including shift rotations, weekly offs and exceptions. Never invent
assignments, names, locations or dates. If the source is ambiguous or missing
required information, ask me to clarify before generating the file.

Output one JSON object keyed by ISO dates in YYYY-MM-DD format for the requested
month only. Each date maps shift or status names to arrays of strings. Use these
exact working shift keys where applicable
  6 AM - 3 PM IST
  2 PM - 11 PM IST
  10 PM - 7 AM IST
Use WO for weekly off, Leave for leave, CO for compensatory off, FH for fixed
holiday and Holiday for holidays, when supported by the source. Keep each
person in exactly one group per date. For working days, format each string as
"Full Name | WFO | Pune" or "Full Name | WFH | Noida", using the actual tags.
For non-working days use "Full Name | Pune" or "Full Name | Noida" when the city
is known. If a tag is unknown, omit it instead of guessing. Do not add fields,
comments, totals or markdown fences.

Example of the structure only
{
  "2026-12-01": {
    "6 AM - 3 PM IST": ["Example Person A | WFO | Noida"],
    "2 PM - 11 PM IST": ["Example Person B | WFH | Pune"],
    "WO": ["Example Person C | Pune"]
  }
}

Before returning, check that the JSON parses, dates belong to the requested
month, all source assignments are accounted for, and no person is duplicated
on a date. Return only the complete valid JSON, with no explanation or code
fence, once any needed clarifications are resolved.
```

Save the result as `YYYY/Mon.json`, for example `2027/Feb.json`, and review it
against the source roster before publishing.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose the `main` branch and `/ (root)` folder, then save.
4. Open the published GitHub Pages URL after deployment completes.

## Customization

- Change the default selected team member by editing `selectedUser` near the start of the script in `index.html`.
- Update shift names, colors, and icons in the `shiftStyles` object.
- Add or adjust chronological shift ordering in `shiftOrder` and non-working status ordering in `nonWorkingShiftOrder`.
- The page title and visible `ShiftTracker` heading are set in `index.html`.

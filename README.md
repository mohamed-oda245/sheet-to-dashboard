# Sheet to dashboard

Drop a messy CSV, get a cleaned file and a dashboard, with a log of every change made to the data.

Open `index.html` in a browser. No install, no build step, no key, no upload: the file is read in the tab and nothing leaves it.

There is no automated test suite and no CI here. The numbers below are checked by hand: `index.html?selftest=1` prints them for a person to read, and that is the only check this repo has.

## What it actually does

Three sample files are built in, each broken in the ways real exports are broken. Load one and the page shows every step it took:

- trims stray spaces from text cells
- drops empty rows and exact duplicate rows
- works out whether slash dates are DD/MM or MM/DD from the column itself, and says how many were ambiguous
- rewrites every date to YYYY-MM-DD
- parses numbers that carry currency symbols, thousands separators or brackets for negatives
- fills blank numbers with the column median, and blank text with "unknown"
- merges spelling variants of the same category (for example `Google`, `google`, `GOOGLE`)
- removes a row that repeats a record already in the file once the values are normalised

Then it draws the dashboard: the value by month, the value by category, a row count, a total, an average, and a before-and-after panel for cells filled, date formats and duplicate records. The cleaned CSV downloads from the page.

## The audit page

`audit/` is the same cleaning engine pointed at a different job. Drop a prospect's file and it writes the one-page audit you can send them: the issues it found with counts, what the numbers already say, the questions that decide the work, and what the deliverable would be. Print or save it as PDF, or copy the text. It refuses to claim a month-on-month change when the last month is only partly covered, and says so instead.

## What it does not do

It is not a data warehouse and it does not guess at meaning. Column types are inferred from the values, so a column that is 40% dates will be treated as text. It fills blanks with the median rather than dropping the row, which is a choice you can disagree with; the log tells you how many it filled so you can check.

## Running it

```
git clone https://github.com/mohamed-oda245/sheet-to-dashboard
cd sheet-to-dashboard
open index.html        # macOS
xdg-open index.html    # Linux
```

To check the cleaning logic without a browser, open `index.html?selftest=1` and read the `<pre id="selftest">` block: it prints, for each sample, the row count before and after, the column types it detected, and every change it made.

## Built with

Plain HTML, CSS and JavaScript in one file. No dependencies, no CDN, no tracking.

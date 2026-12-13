# AI & DS Stage 2 timetable

A static site for AI & DS Stage 2. Semester 1 is over, so the timetable is down: the home page says so, and the attendance page stays up so students can see and export their final record.

## Bring the timetable back next semester

1. Run `git revert` on the commit named "Remove the Semester 1 timetable". That restores the group timetable, the build-your-own page and their sections in this README.
2. Set `ended` to `null` in `config/semester.json`, and set `start` and `weeks` if you know them.
3. Update `config/meetings.json` with the new Teams links.
4. Put the new FET export in `Raw Time Table`, replacing the old one, and run `node scripts/build-data.mjs`.

Old attendance marks don't clear themselves, so tell students to export a backup and erase their marks before the new semester.

## Deploy to Netlify

Every push to `main` runs `.github/workflows/deploy.yml`. The workflow rebuilds `site/data.js` from the raw export, then publishes the `site` folder to Netlify. A parse error fails the run and nothing is published.

The workflow needs two repository secrets, set under Settings, Secrets and variables, Actions:

| Secret | Where to find it |
| --- | --- |
| `NETLIFY_AUTH_TOKEN` | Netlify, User settings, Applications, Personal access tokens, New access token. |
| `NETLIFY_SITE_ID` | Netlify, your site, Site configuration, Site details, Site ID. |

To run a deploy without pushing, open the Actions tab, choose "Deploy to Netlify", and select "Run workflow".

To preview locally, open `site/index.html` in a browser.

## Semester dates and holidays

`config/semester.json` holds what the FET export doesn't:

- `start`: the Monday of week 1, as `YYYY-MM-DD`.
- `weeks`: how many teaching weeks, from 1 to 30.
- `holidays`: single days as `{ "date", "name" }`, or ranges such as a study week as `{ "from", "to", "name" }`.
- `ended`: the last day of the semester once it is over, or `null` while it runs. The attendance page counts no classes after it.

The build stops with an error if a date is malformed, `start` isn't a Monday, `weeks` is out of range, or a range runs backwards. Check the holiday list against the government gazette each year.

## Attendance

`attendance.html`, linked as "Attendance" in the header, lets a student mark each class as Attended, Missed or Cancelled once it has started. Each lecture and tutorial is counted separately.

- Your group chooses whose classes to count: a group, or "My week" for the week saved earlier on the build-your-own page.
- To mark lists the classes that have started and have no mark yet. Holidays from `config/semester.json` are skipped. The three most recent days are open, and older ones are folded away.
- By lecture and tutorial shows the attendance percentage for each part and how many classes were missed against the number allowed. The count covers every class from the start date to the semester end. Cancelled classes don't count either way.
- Settings sets the target (80% by default), the start date and the semester end. When `start` and `weeks` are set in `config/semester.json`, they are the defaults. Until then, tracking starts on the Monday of the first visit and runs for 12 weeks.
- Marks are stored in the browser only. Settings can export them to a `.json` file and import them back.

Each mark stores the part it belongs to, so totals survive a new FET export. A mark whose session no longer exists still counts, and is listed as no longer in the timetable.

## Files

| File | Purpose |
| --- | --- |
| `scripts/build-data.mjs` | Parses the FET export into one list of sessions, each with the groups that attend it. |
| `config/semester.json` | Semester start, length, and holidays. Edit by hand. |
| `config/meetings.json` | Teams links for online sessions. Edit by hand. |
| `site/index.html` | The "Semester 1 is over" home page. |
| `site/data.js` | Generated data. Do not edit by hand. |
| `site/model.js` | Derived values: display labels, visible days, hour range, per-group and compare statistics, holidays, the weekly parts each module needs, a custom week from its ids, and date helpers in the timetable's time zone. |
| `site/attendance.html`, `site/attendance.js` | The attendance page: marking, per-part totals, settings, backup. |
| `site/attendance-core.js` | Attendance counting with no DOM: classes in a date range, which have started, totals and how many can still be missed. |
| `site/ics.js` | Builds calendar files. Only `scripts/build-data.mjs` uses it while the timetable is down. |
| `site/styles.css` | Light and dark themes. Module colours are the `--m0` to `--m4` tokens. |

# Exam seating

The website version of the Exam Seating Plan desktop app. It's one file, `index.html`, served by GitHub Pages at https://mrowoyemi.github.io/exam-seating/ (or open it straight from disk).

- **Open spreadsheet** (or drop one on the page): an Excel workbook with one sheet per exam. Each sheet needs a heading row with a name column (Full Name, or Surname + Forename) and one more, such as Candidate Number or Reg Group. Above the headings: the date, start time and length, either as one cell (`12/05/2026, GCSE Computer Science Paper 1, Start: 9:00am, Duration: 1h 30m`) or as `Date:` / `Start:` / `Duration:` / `Paper:` cells.
- **Rooms**: exams with the same date and start time are one session and share the rooms. A Location/Room column puts candidates in that room; everyone else goes to the rooms set up for their access arrangement (Set up), then to General rooms, biggest first. Print plans and registers per room or for the whole session.
- **Exams**: check and edit each exam's name, date, start and length; edits are kept in this browser for that spreadsheet.
- **Slips**: each candidate's exams with room and seat.
- **Set up**: rooms, seats, rows, and which arrangement each room is for.

Spreadsheets are read in the browser and never uploaded. Room settings and exam-date edits are kept in localStorage; candidate data is never stored. The spreadsheet reader is SheetJS Community Edition 0.20.3 (Apache 2.0, licence in `vendor/LICENSE`), kept in `vendor/` so school web filters that block CDNs can't break it.

The look follows the desktop app: its App Logo (`assets/app-logo.png`, also the tab icon and loading screen), the school crest (`assets/school-logo.png`, on the header and every printout), Roboto (SIL Open Font License, `vendor/fonts/OFL.txt`) and its green and amber colours.

Never commit a real exams spreadsheet to this repo.

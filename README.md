# Matter Time

A private, offline time ledger for lawyers. Record time against matters in minutes, tidy up entries before billing, import existing Excel timesheets, and see where your hours went. It's a single HTML file: no server, no build step, no tracking.

**[Try it live →](https://vaibkoder.github.io/matter-time/)**

![Time entries view](docs/screenshot-entries.png)

## Why

Fee earners record time all day, but firm billing systems are often slow to search, awkward to correct, and say little about your own workload. Matter Time is a personal ledger that sits next to the firm's system: quick to key time into, easy to clean up, and built so the data never leaves your machine.

## Features

**Key time**
- Matter search by file name, matter number or client, with keyboard navigation
- Narrative suggestions drawn from earlier entries on the same matter
- All time stored as whole minutes. No billing-unit rounding.

**Organise entries**
- Filter the ledger by text, matter and date range, and export the current view to CSV
- **Consolidate** several entries into one combined entry. The originals are kept, and reverting the combination restores them.
- **Move** entries between matters in bulk, with undo
- A matter register with open and closed status, duplicate-matter review and client workstreams

![Matter register](docs/screenshot-matters.png)

**Import Excel timesheets**
- Reads `.xlsx` workbooks in the browser, using the bundled JSZip and a hand-written OOXML reader
- Maps worksheet rows to matters and suggests links for missing or misspelled matter names within the same client
- A review step shows automatic corrections and anything that needs a decision before data is imported

**Stats**
- Billable hours by day, week and client, plus your busiest *n*-day stretch
- Calendar heatmap, plus offline SVG graphs: sustained intensity, timeline, weekday pattern and distribution
- Singapore public holidays (2020–2027) built in for the workday and weekend split

![Stats view](docs/screenshot-stats.png)

## Privacy and storage

- A strict Content Security Policy (`default-src 'none'; connect-src 'none'`) means the page can't make network requests.
- Data is saved in the browser's `localStorage`. In Chromium browsers you can also connect a JSON data file on disk that autosaves through the File System Access API.
- You can download and restore backups as JSON at any time.

## Try it

1. Open the [live version](https://vaibkoder.github.io/matter-time/), or download `index.html` and open it in a modern browser. Chrome or Edge is recommended for the data-file autosave feature.
2. To explore with demo data, go to **Save & backup**, choose **Restore JSON backup** and pick [`examples/sample-backup.json`](examples/sample-backup.json). Everything in it is fictional.

## Tech notes

- Vanilla JavaScript, HTML and CSS in one file, with no frameworks or dependencies to install
- [JSZip](https://github.com/Stuk/jszip) v3.10.1 is inlined for reading `.xlsx` files (MIT license, notice kept in the source)
- Saved data is validated on load. Saves use revision checks so two open tabs don't overwrite each other.

## License

[MIT](LICENSE). JSZip is included under its own MIT license.

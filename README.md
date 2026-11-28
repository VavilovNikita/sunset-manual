# sunset-manual

Staff manual for the Sunset hotel system, in English and Thai, with screenshots.
It is a static site: plain HTML and images, no build step and no backend.

- `site/`: what nginx serves (`index.html` picks the language, then `en/`, `th/` and `img/`).
- `src/`: the text of each language (`body-en.html`, `body-th.html`) and the shared styles (`style.css.part`).
- `src/tools/assemble.py`: rebuilds `site/en/index.html` and `site/th/index.html` from `src/`.

## Editing

1. Change `src/body-en.html` and/or `src/body-th.html`.
2. Rebuild both pages:

   ```
   cd src
   python3 tools/assemble.py en ../th/ site ../site
   python3 tools/assemble.py th ../en/ site ../site
   python3 tools/updates.py ../site
   ```

   (`assemble.py` needs Pillow, as before; `updates.py` builds the "What's new" pages and their feed, see below.)

3. Commit both `src/` and `site/`.

New screenshots go into `site/img/` and are referenced as `img/<name>.jpg` in the body files.
All names and figures in the screenshots are demo data from a local test deployment, never production.

## Adding a release note

There is **at most one note per hotel day** (Asia/Bangkok), `src/updates/<YYYY-MM-DD>.<lang>.html`, named by the day the changes went out. A change staff will see is written into the file of today, under its area, as **New** or **Fixed**; if today has no file yet, create it. A second file for the same day is not possible: add to the one that is there and merge duplicates into one item (a feature and its later fixes are one line in New plus lines in Fixed). Note that the hotel is ahead of Europe: after midnight in Bangkok it is already the next day's file.

Notes written before this rule cover a hotel week (`<monday>-week.<lang>.html`, up to the week of 23 November 2026). They stay as they are, with their addresses; no new weekly file is accepted.

1. The file starts with a comment block, then the body. Without a `title:` line the title is the date ("28 November 2026", "28 พฤศจิกายน 2026"); give one only when the day was one notable release. `summary:` is required: it is the line in the list and the text of the message the directors get, so it carries no review marks or other notes for editors (a Thai note's "awaiting a native review" line goes at the end of its body). Both are plain text, no HTML.

   Example, `src/updates/2026-12-03.en.html`:

   ```
   <!--
   summary: One line for the list and for the directors' message.
   -->
   <section data-area="front-desk">
   <h4>New</h4>
   <ul>
     <li><b>What staff do differently.</b> Who it is for (CASHIER and above). <a href="{manual}#booking-page">Booking page</a>.</li>
   </ul>
   <h4>Fixed</h4>
   <ul>
     <li>One line per fix, no link unless a manual section changed.</li>
   </ul>
   </section>
   ```

2. Sections follow the order of the admin menu: `front-desk`, `rooms`, `restaurant`, `spa`, `gym-lighting`, `staff`, `reports`, then `pos` (the phone) and `guest-site` only when they changed. Leave out an area with no changes. Inside a section: `<h4>New</h4>` first, then `<h4>Fixed</h4>`, each at most once (Thai: ใหม่ / แก้ไขแล้ว). The area heading is added by `updates.py`. Technical changes (code, tests) do not go in.
3. Every New item names the roles it is for and links the manual section with `{manual}#section-id` (the same-language manual); `{img}name.jpg` is a screenshot from `site/img/`. Only the English file is needed to publish; a note without the other language is listed marked "Thai only" / "English only" (the Thai is awaiting a native review in any case).
4. Rebuild (the three commands above). This writes `site/<lang>/updates/index.html` (the list, grouped by month, newest first, one row per note), one page per note, and `site/updates.json`. `updates.py` stops with a clear message if a file name is not a date, if a day has two files, if an area is unknown or out of menu order, or if New/Fixed are missing or in the wrong order.
5. `src/updates/redirects.txt` keeps the addresses of earlier release pages alive (a stub page sends on to the note that holds them); add a line there only if you ever rename or merge a note file.
6. Commit `src/` and `site/` and push to `main`: the deploy and the message to the directors follow by themselves (publishing is what sends it: the backend reads the published `updates.json`). A `site/` that is not rebuilt from `src/` stops the deploy, see `deploy/DEPLOY.md`, "Every update".

The pages sit under `/manual/` like the rest, so the staff-session check in nginx covers them; no nginx change is needed (links are relative).

## The feed (`site/updates.json`)

The backend (repository `sunset`) reads this file from the published folder every 10 minutes and tells the directors about a new note. **It is a contract between the two repositories**: change a field only together with the backend.

```
{
 "version": 1,
 "entries": [
  {
   "id": "2026-11-28",
   "date": "2026-11-28",
   "title":   { "en": "28 November 2026", "th": "28 พฤศจิกายน 2026" },
   "summary": { "en": "One line.", "th": "..." },
   "page":    { "en": "en/updates/2026-11-28.html", "th": "th/updates/2026-11-28.html" }
  }
 ]
}
```

- One entry per note, newest first. Data only, no HTML.
- `id` is the file name without the language (a weekly note: `2026-11-23-week`). **It must never change once published**: the backend remembers announced notes by it, so a renamed note is a new note.
- `date` is the hotel day (a weekly note: its Monday). The backend announces only notes dated yesterday or later, so publishing an old note sends nothing.
- `title`, `summary` and `page` have a key per language that exists (`en`, `th`). `page` is relative to the manual's address (`https://sunsetsamui.com/manual/`).

## Deploying on the VPS

nginx serves `site/` directly from a clone of this repository. To update the VPS, run `git pull` in that clone; there is nothing to restart.

`deploy/nginx-manual.conf` has the nginx part, and `deploy/DEPLOY.md` has the steps.

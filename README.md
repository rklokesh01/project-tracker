# Project Tracker

A one-file, white-sheet project tracker for solo founders and builders.

- Table view with **status, priority and tag chips**, next action, due date (overdue turns red), to-do progress, last updated
- Click any row to open its **notes page**: headings, bold/italic, checklists, lists, quotes, links
- **Attach images and files**: use 📎 Attach, paste a screenshot, or drag and drop. Big photos are shrunk automatically
- Search across names, tags and notes. Filter by status or tag, and sort by any column
- Shortcuts: `N` = new project, `Esc` = close page
- Click the "Projects" title to rename your sheet

## Host it on GitHub Pages

1. Create a new repo on GitHub (e.g. `projects`).
2. Upload `index.html` (and this README) to the repo.
3. Go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute your tracker is live at `https://<your-username>.github.io/projects/`.

## Where your data lives

Your projects, notes and attachments are stored **in your browser** (IndexedDB) on the device you use. They are **not** pushed to the GitHub repo, so a public repo never exposes your notes.

- **Back up / move devices:** `•••` → **Export backup** saves one `.json` file with everything, images included. Use **Import backup** on another browser or device.
- Clearing site data for the page also deletes your projects, so export now and then.

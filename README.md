# CaptionKit-App

Update feed for the **CaptionKit App** by Motionsfly — the desktop app (Windows / macOS) and
**CaptionKit Web** (https://motionsfly.com/app/) read [`software.json`](software.json) from the `main` branch
and show an **Update available** bar when a newer version is published.

## Announce a new version
1. Open `software.json` → ✏️ Edit.
2. Desktop app: raise `"version"` (e.g. `1.2.2` → `1.3.0`) and edit `"date"`, `"title"`, `"notes"`.
3. Web app: do the same inside the `"web"` section.
4. **Commit changes** — apps pick it up at their next check (launch / every few hours).

The version number must always go **up**, otherwise no update bar is shown.

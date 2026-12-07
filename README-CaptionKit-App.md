# CaptionKit App — update feed

The **CaptionKit desktop app** (Windows / macOS) and **CaptionKit Web** (https://motionsfly.com/app/)
read `software.json` from this repository (branch `main`) and show an **Update available** bar
when a newer version is published.

## How to announce a new version
1. Open `software.json` → click the ✏️ (Edit) button.
2. Desktop app: change `"version"` (for example `1.2.0` → `1.3.0`), `"date"`, `"title"` and the `"notes"` list.
3. Web app: change the same fields inside the `"web"` section.
4. Click **Commit changes**. Every app shows the update within a few hours (or at the next launch).

`"download.page"` is where the desktop **Download** button goes (Gumroad library).
`"critical": true` keeps the update bar from being dismissed.

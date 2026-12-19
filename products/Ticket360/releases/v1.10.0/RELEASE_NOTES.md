# 🚀 Ticket360 v1.10.0 Release Notes

> **Release Version:** `1.10.0`  
> **Release Type:** Minor Feature & Fix Release  
> **Target Platforms:** Chrome, Firefox, Edge, Opera  

Everything new since v1.9.0. For the v1.9.0 notes, see [RELEASE_NOTES_1.9.0.md](./RELEASE_NOTES_1.9.0.md).

---

## 🌟 New Features

### Teams (#6)
* **Team configuration:** One screen: your teams on the left; the selected team on the right with its members beside a searchable people list. Hover a person and click **Add**, tick several and press *Add selected*, or move someone from another team in one click. A person is always in exactly one team.
* **Assignee directory:** Ticket360 keeps its own list of assignees, filled from the tickets your widgets already fetch (no extra Jira call). The email is the unique key (Jira id when there is no email), and it stays up to date on every fetch without duplicates.
* **Team email:** Give a team an optional email or mailing list. It shows under the team name in pivots and the trend report, and is a mailto link in copies. No email, no clutter.
* **Import / export teams:** Export to JSON, download a template, and import with a preview. Choose **Merge** or **Replace all**. Teams are included in backup, restore and de-identified exports.
* **Report by team:** **Team** is a field for charts, pivots, ticket list and drill-down columns, *Group by* and *Copy as HTML*, and has its own *Status / Team* view in the trend report with clickable counts.
* **Team badge wherever an assignee appears:** ticket lists, pivots, drill-downs, pinned tickets, the 360 view, assignee history, JQL results and the age report show the person's team (hover for the team and its email; a dashed *No Team* badge otherwise). Copies carry `Name (Team)`, and a switch in **Options → Teams → Copy & export options** turns that off.
* **Smarter matching:** names are matched ignoring case, punctuation, *Last, First* order and middle initials, name-only cells are resolved through the real Jira user (id, email, username) first, and a name match is used only when exactly one person fits.
* **Member details:** the eye button in **Options → Teams** shows a member's name, email, Jira id and a match check against the Jira users seen on your tickets.
* **Safety net:** teams are backed up locally on every change and restored automatically if found missing; anyone found in more than one team is taken out of those teams and listed in a notice.
* **Delete people:** remove one or many people from the assignee directory from **Options → Teams**; deleted people stay out when the directory syncs from your tickets.

### Dashboard widgets
* **Ticket Age (SLA) widget (#10):** plots tickets by age against your SLA, with slim stat chips (over SLA, median, average) above a chart that fits its widget, and a legend on the right (wide) or below (narrow). Includes a trend report, a Copy button, and a per-ticket history report (longest owner, longest status, full timelines).
* **Pivot and matrix tables:** full cell borders, readable on light and dark themes.
* **KPI cards:** large centred counts with the percentage and change badges underneath, and numbers that count up on load and animate when they change (honours reduced-motion). Cards keep a standard height, and any space below lists each bucket's tickets per team, as many as fit. With no teams configured, it lists the current assignees and their counts instead.
* **KPI Group By:** a new *Group By* tab on KPI widgets lets you pick one field (default **Team**) for the lists shown under each card.
* **Always-on KPI cards:** *To Do*, *In Progress* and *Done* cards always show, even when their count is 0.
* **Field age badges:** a clock button on *Assignee* and *Status* cells shows how long the ticket has held that value and what it was before (cached after the first pull). Copies from the drill-down include the age, e.g. `In Review (3d 4h, prev 2d)`, for tickets whose age was already pulled.
* **Held For history:** field history in the 360 drawer has a new *Held For* column.
* **Stacked drawer:** the drill-down window stays open and the 360 drawer opens above it, so you no longer lose your place.
* **JQL change log:** changing a widget's JQL asks you to confirm resetting its trend history (in Options and in the inline editor). Each change is logged and flagged on the trend chart, the snapshot table and a change log, and the log is included in backup and restore.

### Widget archive, import and export (#12, #13)
* **Archive a widget:** hides it but keeps its configuration and data; restore it from *Archived Widgets* in Options > Dashboard. Delete and Archive both ask for confirmation, and Delete also removes the widget's cached data and trend history.
* **Export and import one widget:** save a widget's configuration and data to JSON, import it as a new widget, or into an existing one to restore it.

---

## 🐞 Critical fixes
* **Teams now save at any size:** teams were kept in synced storage, which refuses items over 8 KB. Large imports silently failed and reverted on refresh. Teams now live in local storage, existing teams migrate automatically, and a failed save shows an error instead of success.
* **Team counts on KPI widgets:** KPI widgets did not fetch the assignee, so their tickets could not be matched to a team. Trend snapshots already recorded are not corrected.
* **Empty KPI card message:** clicking a card with a 0 count used to show a barely visible, unstyled line at the bottom-left that vanished after 4 seconds. It is now a proper notification card (top-right, with icon and close button) that stays for 6 seconds. The same fix applies to every dashboard notification.
* **Table borders:** pivot and matrix tables now draw a full grid, with a border around every cell and the table, in both light and dark themes. Before, only the frozen Total column had a visible edge.
* **Right-click Open in Jira (#11):** uses your *Jira Web/Browser URL* instead of the API URL; the Linux default shortcut is now **Alt+Shift+K** (Firefox reserves `Ctrl+Shift+K`).

---

## 🔄 Import & export at a glance
* **Full backup / restore:** includes dashboard widgets, archived widgets, **teams**, the assignee directory, trend history, the JQL change log and settings.
* **Teams only:** *Options → Teams → Export / Import / Template*, with a Merge or Replace-all preview.
* **Single widget:** export or import one widget's configuration and data.
* **De-identified export:** teams are anonymised along with tickets and users.

## ⚠️ Changed
* Deleting a widget also removes the data stored for it.
* Teams are stored in local storage rather than synced storage, so they are no longer synced between browsers; use *Export teams* to share them.

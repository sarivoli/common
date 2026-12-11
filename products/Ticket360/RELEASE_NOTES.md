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

### Dashboard widgets
* **Ticket Age (SLA) widget (#10):** plots tickets by age against your SLA, with slim stat chips (over SLA, median, average) above a chart that fits its widget, and a legend on the right (wide) or below (narrow). Includes a trend report, a Copy button, and a per-ticket history report (longest owner, longest status, full timelines).
* **KPI cards:** large centred counts with the percentage and change badges underneath, and numbers that count up on load and animate when they change (honours reduced-motion). Cards keep a standard height, and any space below lists each bucket's tickets per team, as many as fit. With no teams configured, it lists the current assignees and their counts instead.

### Widget archive, import and export (#12, #13)
* **Archive a widget:** hides it but keeps its configuration and data; restore it from *Archived Widgets* in Options > Dashboard. Delete and Archive both ask for confirmation, and Delete also removes the widget's cached data and trend history.
* **Export and import one widget:** save a widget's configuration and data to JSON, import it as a new widget, or into an existing one to restore it.

---

## 🐞 Critical fixes
* **Teams now save at any size:** teams were kept in synced storage, which refuses items over 8 KB. Large imports silently failed and reverted on refresh. Teams now live in local storage, existing teams migrate automatically, and a failed save shows an error instead of success.
* **Team counts on KPI widgets:** KPI widgets did not fetch the assignee, so their tickets could not be matched to a team. Trend snapshots already recorded are not corrected.
* **Right-click Open in Jira (#11):** uses your *Jira Web/Browser URL* instead of the API URL; the Linux default shortcut is now **Alt+Shift+K** (Firefox reserves `Ctrl+Shift+K`).

---

## ⚠️ Changed
* Deleting a widget also removes the data stored for it.
* Teams are stored in local storage rather than synced storage, so they are no longer synced between browsers; use *Export teams* to share them.

# 🚀 Ticket360 v1.9.0 Release Notes

> **Release Version:** `1.9.0`  
> **Release Type:** Minor Feature & Fix Release  
> **Target Platforms:** Chrome, Firefox, Edge, Opera  

Everything new since v1.8.0. For the v1.8.0 notes, see [RELEASE_NOTES_1.8.0.md](./RELEASE_NOTES_1.8.0.md).

---

## 🌟 New Features

### Dashboard widgets
* **Edit a widget's query in place:** The code (`</>`) button on a JQL widget now lets you edit its query, with live validation, **Save & Refresh** and **Reset**. Trend history is kept.
* **Rearrange widgets on the dashboard:** Drag a widget by its grip icon, or use the left and right arrows in its header. The order is saved and also shows in Options.
* **Even widget heights:** Cards in a row share one height (440px by default) and long content scrolls inside the card. Charts scale to the card, KPI-only rows stay short, and a row's last card widens to fill empty columns.
* **Frozen pivot totals:** The header row, Total row and Total column stay visible while a pivot widget scrolls.
* **Status changes by day:** Click a date in the trend report to see which tickets moved from which status to which, by whom and when.
* **Tickets behind each count:** Click an Open, In Progress, Resolved or Total count to see those tickets and their status history in a side panel.
* **Ticket age and time in status:** The history shows each ticket's age, time in its current status and time spent in each previous status.
* **Counts and copy in the trend panel:** See totals by status or move, and copy the whole list or one ticket's history as a table.

### Drill-downs and tables
* **Group by in drill-downs:** Split a drill-down table into collapsible groups with group totals and an overall total. Totals follow your filters.
* **Group dates by day:** Date and date-time fields group by calendar day in drill-downs, pivots and charts, with labels such as `2 days ago (Dec 1, 2026)`.
* **Relative dates in Ticket List widgets:** Each date cell shows the relative value with the actual date or date and time under it. Fields without a time use calendar days.
* **Issue Key column everywhere:** Issue Key leads drill-down and list tables and can be chosen in every field selector.
* **Shift+Click to open in Jira:** A normal click on an issue key opens the 360° view. Shift+Click opens the ticket in Jira in a new tab.

### Copy and share
* **Copy Filtered or Copy All:** Copy every row that matches your filters across all pages, or the whole data set.
* **Relative and actual dates when copying:** Copied tables keep the relative date next to the actual date.

---

## 🐞 Fixes
* **Daily trend counts:** Every JQL widget now records a snapshot on each live fetch, and opening the trend report refreshes today's count.
* **Resolved count in trend reports:** Resolved tickets are now counted even when the widget hides them, instead of showing 0.
* **Drill-down filters:** Sorting a column, changing Group by or configuring fields no longer resets your filters.
* **Pivot copy:** A pivot widget now pastes as one table with title, query, headers, totals, issue count and generated time.
* **Field selection sync:** Changing your selected fields now applies to open dashboards, drill-downs, Options widget editors and the popup without a reload. Removed custom fields are hidden from columns and cleared from the Pivot designer.
* **Missing field values:** Widgets and drill-downs fetch a fuller set of standard and custom fields, and fill in values missing from older cached data.
* **Stale data:** A slow, older request no longer overwrites a newer widget load, and an open Options page no longer saves old values over changes made elsewhere.

---

## ⚠️ Changed
* The per-widget **Smart Date Display** switch has been removed. Ticket List widgets now always show both the relative and the actual date.
* A pivot or chart widget already built on a field you later remove keeps that field until you change it.

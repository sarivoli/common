# Ticket360 v1.10.1 Release Notes

> **Release Version:** `1.10.1`
> **Release Type:** Patch (bug fix)
> **Target Platforms:** Chrome, Firefox, Edge, Opera

For the v1.10.0 notes, see [RELEASE_NOTES.md](../1.10.0/RELEASE_NOTES.md).

---

## Fixes

* **Empty queries no longer show every cached ticket.** When a widget's JQL or filter was valid but matched nothing (for example `(filter=45135) AND status NOT IN (...)`), the pivot table fell back to all locally cached tickets and showed thousands of rows. A live result that is empty now shows "No tickets match this query."
* **Cache fallback is per query.** KPI, ticket list, chart, pivot, drill-down, JQL search and the popup now use only the cached tickets that match that widget's own JQL when Jira cannot be reached. They no longer show the whole cache.
* **Drill-down only falls back on network errors.** JQL syntax and authentication errors are shown as errors instead of being replaced by cached data.
* **One demo-mode flag.** Sample tickets for a query that matches nothing are shown only in demo mode, never offline or live.

## Improvements

* **Cache details in Options.** The Storage card on the Overview tab and the Manage & Clear Local Storage dialog now show the number of cached tickets and when they were last cached.

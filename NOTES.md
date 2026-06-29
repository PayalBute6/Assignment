# NOTES.md

## Summary of Changes

### Fix 1: Corrected SQL operator precedence
* **Issue:** Missing parentheses in the query `archived = FALSE AND title LIKE :term OR description LIKE :term AND ...` allowed archived tasks to return if search terms matched the description, and bypassed status filters.
* **Discovery:** Reviewed native SQL in `TaskRepository.java`.
* **Fix:** Grouped `LIKE` clauses in parentheses in the Spring Repository, `search_tasks.sql`, and PL/SQL script.
* **Result:** Search excludes archived tasks and applies status filters correctly.

### Fix 2: Handle invalid status values safely
* **Issue:** Invalid status inputs caused `TaskStatus.valueOf(...)` to throw `IllegalArgumentException`, crashing with HTTP 500.
* **Discovery:** Inspected request parsing in `TaskController.java`.
* **Fix:** Wrapped enum parsing in a try-catch returning a `400 Bad Request` showing valid enums.
* **Result:** Clean validation feedback instead of server crashes.

### Fix 3: Reset page when filters change
* **Issue:** Changing search/status filters kept the current pagination page, yielding empty lists on shrunken subsets.
* **Discovery:** Tested changing search terms while on later pages.
* **Fix:** Added a `useEffect` in `App.jsx` to reset the page index to 1 when filters change.
* **Result:** Always displays results from Page 1 on filter changes.

### Fix 4: Added debounce to search query
* **Issue:** Keystrokes fired instant requests, leading to server load and race conditions.
* **Discovery:** Noted lack of throttling in `useTasks.js` and high complexity backend delays.
* **Fix:** Debounced the `query` input by 400ms inside `useTasks.js`, keeping page/status updates instant.
* **Result:** Failsafe loading states and drastically reduced API requests.

### Fix 5: Database-level pagination
* **Issue:** Slicing results with `subList` in memory fetched all database matching tasks into JVM memory first.
* **Discovery:** Noted absence of `Pageable` in `TaskRepository.searchTasks()`.
* **Fix:** Changed Repository to accept `Pageable` and return `Page<Task>` with a SQL count query.
* **Result:** The database now natively handles slicing via `LIMIT`/`OFFSET`.

### Fix 6: Sequential serial numbers
* **Issue:** Table displayed descending, non-contiguous database PK IDs.
* **Discovery:** Noted `<td>{task.id}</td>` used inside `TaskTable.jsx`.
* **Fix:** Computed row serial numbers globally using `(page - 1) * 10 + index + 1`.
* **Result:** Sequential and consecutive index numbering across pages.

## What I Chose Not to Change
* **Full Redux/Context state:** Kept state localized since the dashboard layout is simple and self-contained.

## Biggest Remaining Risks
* **No Database Indexing for Search:** H2 does not naturally index leading wildcard text searches (`LIKE '%term%'`), which can cause database bottlenecks as the record size scales.

## Tools/AI Used
* Used **Antigravity (Gemini)** to identify logical errors, refactor DB queries to `Pageable`, implement debounce timeout hooks, and structure notes.

# Known Issues

Found during Playwright smoke test on `new_features` branch (2026-12-10).

- **`PurchaseOrderModal` fails to resolve** — Vue warn on every page load, triggered from `Dashboard`. Component is referenced but not registered/imported.
- **`GET /api/tasks` returns 404** — fires on every page load (`client/src/App.vue` → `loadTasks`), endpoint doesn't exist on the backend.
- **`client/src/views/Reports.vue` has leftover debug `console.log` calls** (around lines 18-129) firing on every render.

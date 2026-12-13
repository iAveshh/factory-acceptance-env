# Review: Count the todos (issue-1), PR 2

Reviewed: `git diff origin/main...HEAD -- src test` (base `origin/main`; local `main` ref is not present in this checkout).

## Spec compliance (factory-evidence/issue-1/spec.md)

| Criterion | Result | Evidence |
|---|---|---|
| 1. Fresh server: 200 and `{"count": 0}` | Met | `src/server.ts` new branch returns `{ count: store.list().length }`; test "GET /todos/count is 0 on a fresh server" |
| 2. 200 with `content-type: application/json` | Met | `send()` sets `application/json`; test "GET /todos/count is JSON and ignores the query string" asserts the header |
| 3. Two POSTs, one completed, count is 2 | Met | test "GET /todos/count counts completed todos too" |
| 4. `?x=1` returns the same result | Met | routing uses `url.pathname`; same test as criterion 2 asserts `{count: 0}` with a query string |
| 5. Trailing slash and non-GET return JSON 404 | Met | test "GET /todos/count with a trailing slash or a non-GET method is a JSON 404" |
| 6. Existing tests pass unchanged | Met | `test/server.test.ts` diff is additions only; `npm test` exit 0, 28/28 passing (`test-result.json`) |
| 7. New tests cover criteria 1 and 3 | Met | the two tests above |
| 8. `npm run build` succeeds | Met | `test-result.json` command `npm test && npm run build`, exit 0; `test-output.txt` shows `tsc` exit 0 |

Touched files are exactly `src/server.ts` and `test/server.test.ts`, as the spec states. No change to `src/todos.ts`, `GET /todos`, `POST /todos` or `PATCH` behaviour.

## Correctness

- Route ordering: the new `GET /todos/count` branch sits after `GET /todos` and before the `POST` and `PATCH` handling and the final 404. The PATCH regex `^/todos/([^/]+)/complete$` cannot match `/todos/count`, so there is no conflict.
- `store.list()` (`src/todos.ts`) returns a new array of copies of all todos, including completed ones (`done` is not filtered), which matches the spec assumption. Its length is the count.
- Error paths: the handler cannot throw. Non-GET methods and trailing slashes fall through to the existing `HttpError(404)`, which is JSON.

## Code quality

- No dead code. No unrelated changes.
- Mirrors the style of the existing `GET /todos` branch.
- Minor observation (not blocking): the count calls `store.list()`, which builds an array only to take its length. The spec explicitly chose `store.list().length` and says no change to `src/todos.ts` is needed, so this is left as specified. It is O(n) in the number of todos, which is acceptable for the in-memory store.

## Findings and resolution

- No blocking findings.
- The observation above was noted; no change made, per the spec.

Result: APPROVE for spec compliance and correctness.

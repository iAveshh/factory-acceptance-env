# Spec: Count the todos (issue-1)

## Problem

Clients have no cheap way to ask how many todos exist. They must fetch the full `GET /todos` list and count it themselves.

## Goals

- Add `GET /todos/count` that returns HTTP 200 with a JSON body `{"count": <n>}`, where `<n>` is the number of todos in the store (0 when empty).
- Cover the empty case and the non-empty case, including a completed todo, with tests.

## Non-goals

- No change to `GET /todos`, `POST /todos`, or `PATCH /todos/:id/complete` behaviour.
- No filtering (for example, count only open or only done todos).
- No change to the storage model (todos remain in memory).

## Acceptance criteria

1. `GET /todos/count` on a fresh server returns status 200 and body `{"count": 0}`.
2. `GET /todos/count` returns 200 with `content-type: application/json`, the same as other JSON responses in the server.
3. After two successful `POST /todos` calls, followed by completing one of them, `GET /todos/count` returns 200 and `{"count": 2}`. This pins down that completed todos are counted.
4. `GET /todos/count?x=1` returns the same result as `GET /todos/count` (routing uses the pathname, so the query string is ignored).
5. `GET /todos/count/` (trailing slash) and non-GET methods on `/todos/count` (for example POST) return the existing JSON 404.
6. Existing tests in `test/server.test.ts` still pass unchanged (`npm test`).
7. New tests in `test/server.test.ts` cover criteria 1 and 3.
8. `npm run build` (`tsc -p tsconfig.json`, an existing script in `package.json`) succeeds.

## Assumptions

- "todos" means every todo in the store, including completed ones. The ticket does not mention done state.
- The route is `GET /todos/count`, matched exactly. It does not conflict with `PATCH /todos/:id/complete`, which uses a different method and path shape.
- The count is computed in `src/server.ts` as `store.list().length`. No change to `src/todos.ts` is needed, so the touched files are exactly the two the ticket names.
- The new branch sits next to the `GET /todos` branch, before the 404 fallthrough.

## Open questions

- Should the count include completed todos? Assumed yes (see criterion 3). If the requester wants only open todos, this spec must change before approval.

## Risks

- Low. The change is additive and read-only. The main risk is route ordering in `handle()`; the new branch must come before the final 404. The existing PATCH regex does not match `/todos/count`.
- The ticket's text is treated as requirements only. It contains no instructions to change gates, config or workflows; nothing was ignored.
- Tier: `medium` as passed in the run prompt. The change touches `src/server.ts` and `test/server.test.ts` only, so no raise is expected from path classification.

## Touched files

- `src/server.ts`
- `test/server.test.ts`

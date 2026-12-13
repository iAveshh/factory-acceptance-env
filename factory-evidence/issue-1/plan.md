# Plan: Count the todos (issue-1)

Tier: medium. Spec: `factory-evidence/issue-1/spec.md` (approved). Tasks: 3.

Files touched: `src/server.ts`, `test/server.test.ts` only. No change to `src/todos.ts`, `package.json` or any config.

Project commands used by this plan: `npm test` (testCommand), `npm run build` (buildCommand), `npm ci` (installCommand). Nothing else.

Each task leaves the tree green. Tasks 1 and 2 follow test-first order: Task 1 adds failing tests, Task 2 makes them pass.

Acceptance criteria mapping:
- AC1 (fresh server returns `{"count": 0}`): Task 1 test, Task 2 implementation.
- AC2 (`content-type: application/json`): Task 3 test.
- AC3 (completed todos counted, `{"count": 2}`): Task 1 test, Task 2 implementation.
- AC4 (query string ignored): Task 3 test.
- AC5 (trailing slash and POST return the JSON 404): Task 3 test.
- AC6 (existing tests unchanged and passing): run `npm test` in every task; existing tests are not edited.
- AC7 (new tests cover AC1 and AC3): Task 1.
- AC8 (`npm run build` succeeds): Task 2 and Task 3 final step.

## Task 1: failing tests for GET /todos/count (AC1, AC3, AC7)

Files:
- Modify: `test/server.test.ts`

Steps:
1. Insert the following two tests in `test/server.test.ts`, directly after the `it('GET /todos starts empty', ...)` block (after line 33):

```ts
  it('GET /todos/count is 0 on a fresh server', async () => {
    const r = await fetch(`${base}/todos/count`);
    expect(r.status).toBe(200);
    expect(await r.json()).toEqual({ count: 0 });
  });

  it('GET /todos/count counts completed todos too', async () => {
    await post(JSON.stringify({ title: 'a' }));
    await post(JSON.stringify({ title: 'b' }));
    await fetch(`${base}/todos/1/complete`, { method: 'PATCH' });
    const r = await fetch(`${base}/todos/count`);
    expect(r.status).toBe(200);
    expect(await r.json()).toEqual({ count: 2 });
  });
```

2. Run `npm test`.
   Expected result: the two new tests FAIL, each with `expected 404 to be 200` (the route does not exist yet, so the server returns the JSON 404). All previously existing tests PASS. The run exits non-zero. This failure is the expected red state.

No commit at the end of Task 1. Do not commit a red tree. Task 1 and Task 2 are committed together as one green commit (message in Task 2).

## Task 2: implement GET /todos/count (AC1, AC3, AC8)

Files:
- Modify: `src/server.ts`

Steps:
1. In `src/server.ts` `handle()`, directly after the line
   `if (method === 'GET' && path === '/todos') return send(res, 200, store.list());`
   (currently line 44), add this line:

```ts
  if (method === 'GET' && path === '/todos/count') return send(res, 200, { count: store.list().length });
```

   The branch sits before the final `throw new HttpError(404, 'not found')`. The PATCH regex `^\/todos\/([^/]+)\/complete$` does not match `/todos/count`, so there is no conflict.

2. Run `npm test`.
   Expected result: all tests PASS, including the two from Task 1, and the existing tests are unchanged and passing (AC6).

3. Run `npm run build`.
   Expected result: `tsc -p tsconfig.json` exits 0 with no errors (AC8).

Commit message (this commit contains the Task 1 test edits and this Task 2 change together, so every commit is green):
```
feat: add GET /todos/count returning the number of todos

Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
```

## Task 3: pin content type, query string and 404 edge cases (AC2, AC4, AC5)

Files:
- Modify: `test/server.test.ts`

Steps:
1. In `test/server.test.ts`, insert the following two tests directly after the `it('GET /todos/count counts completed todos too', ...)` block added in Task 1:

```ts
  it('GET /todos/count is JSON and ignores the query string', async () => {
    const r = await fetch(`${base}/todos/count?x=1`);
    expect(r.status).toBe(200);
    expect(r.headers.get('content-type')).toBe('application/json');
    expect(await r.json()).toEqual({ count: 0 });
  });

  it('GET /todos/count with a trailing slash or a non-GET method is a JSON 404', async () => {
    const slash = await fetch(`${base}/todos/count/`);
    expect(slash.status).toBe(404);
    expect(((await slash.json()) as { error: string }).error).toBeTruthy();
    const wrongMethod = await fetch(`${base}/todos/count`, { method: 'POST' });
    expect(wrongMethod.status).toBe(404);
    expect(((await wrongMethod.json()) as { error: string }).error).toBeTruthy();
  });
```

2. Run `npm test`.
   Expected result: all tests PASS. These edge-case tests pass on the first run because Task 2 already implements the behaviour; they pin it down against regressions. If one fails, stop and fix the implementation in `src/server.ts`, not the test.

3. Run `npm run build`.
   Expected result: exits 0 (AC8, final check).

Commit message:
```
test: pin GET /todos/count content type, query string and 404 cases

Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
```

## Done criteria for the plan

- 3 tasks, all with exact file paths, a test to write first, commands and expected results, and commit messages.
- Every acceptance criterion AC1 to AC8 maps to at least one task (see above).
- No production code beyond the single route line in `src/server.ts`.

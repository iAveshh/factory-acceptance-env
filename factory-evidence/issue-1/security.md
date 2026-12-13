# Security review: Count the todos (issue-1), PR 2

Scan performed. Scope: `git diff origin/main...HEAD -- src test` (`src/server.ts` and `test/server.test.ts`). Tier: medium.

| Item | Examined | Result |
|---|---|---|
| Injection | New route reads no request input. Path is matched exactly against `url.pathname`; the query string is ignored and never used. No SQL, shell or template input. | No issue |
| Authorization and authentication | The server has no auth layer before this change, and the new endpoint is read-only. It exposes only a count, not todo content. | No change in posture. No issue introduced |
| Secrets in code or logs | Diff adds no literals, tokens, env values or logging. | No issue |
| Dependency changes | No change to `package.json` or lockfile in the diff. | No issue |
| Unsafe deserialization or command execution | No request body parsing is added. The new branch only calls `store.list()` and `send()`. | No issue |
| Information disclosure | Response is `{"count": n}`, a number only. Error path is the existing JSON 404 with no new detail. | No issue |
| Denial of service | Count does an O(n) copy of the in-memory store per request. Store growth is already bounded only by the existing `POST /todos` behaviour, which this change does not alter. Read-only, no new amplification. | Noted, no new risk |
| Content type | Response is `application/json` via the shared `send()` helper, so no sniffing exposure beyond the existing responses. | No issue |

Result: no security findings. Nothing blocking.

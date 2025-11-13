Web Demo Workflow: Hooking Your Form to `seca serve`
Goal: when a visitor enters `https://example.org` in the demo box, the web tier should kick off a SECA HTTP check and render the results back in the UI.

1. Run SECA in API mode
```bash
seca serve \
  --addr 127.0.0.1:8080 \
  --auth-token $SECA_TOKEN \
  --telemetry-limit 20
```

Ensure this process has access to the same data directory used by the CLI (`$HOME/.local/share/seca-cli` by default) so it can read/write engagements, results, and telemetry.
Use an auth token even internally; your web app will send `X-Auth-Token: $SECA_TOKEN` on every request.

2. Web backend: endpoint orchestration
Implement a backend route (e.g., `POST /demo/run`) that receives the visitor’s target domain. That handler should:

Create a temporary engagement via SECA API:

```
POST /api/engagements
X-Auth-Token: $SECA_TOKEN
Content-Type: application/json

{
  "name": "Demo Run",
  "owner": "web-demo@yourco.com",
  "roe": "Demo ROE",
  "roe_agree": true,
  "scope": ["https://visitor-domain.com"]
}
```

Save the returned id.

Trigger the HTTP check. Two options:

Synchronous: call `seca check http --id <id> --roe-confirm --progress=false --hash sha256` ... from your backend using `exec.CommandContext`. Wait for exit; handle retries/timeouts.

REST (future): once `/api/check/http` is implemented you can POST there instead. For now, calling the CLI is the fastest way.
Poll for completion (if running async). Check the results file:

`GET /api/results/<id>`
`X-Auth-Token: $SECA_TOKEN`
Inspect the JSON’s metadata.completed_at; once set (and the CLI has finished), move to step 4. You can also watch telemetry via `/api/telemetry/<id>?limit=5` to provide progress messages.

Return the data to the frontend. Send the parsed JSON (or only the fields you need) back to the browser. Optionally, cache the run so repeated requests for the same visitor domain reuse the previous result.

Cleanup (optional). If you don’t want demo data piling up, expose a job that deletes demo engagements after e.g. 24 hours (remove entries from engagements.json and the matching results directory).

3. Frontend flow
The form submits to `/demo/run`.
Show a loading state with messages such as “Running secure checks…” (polling your backend while it waits for SECA to finish).
When the backend responds with the results JSON, render whatever insights you like (status table, TLS expiry, etc.).
Handle errors gracefully (400 for invalid domain, 500 for SECA failures). Surface helpful hints (e.g., “We couldn’t reach that host. Make sure it’s publicly accessible.”).
4. Operational considerations
Concurrency limits: The CLI run still respects `--concurrency / --rate`, so set those flags high enough for demo traffic but low enough to protect your infra.
Sandbox scope: For a public demo, restrict the allowed domains (e.g., only let visitors run against hosts you own). Validate inputs before passing them to SECA.
Timeouts: Wrap the CLI invocation in a context with a reasonable deadline (e.g., 90s). If it times out, return a friendly message to the user.
Logging: Capture `stdout/stderr` from the CLI run; pipe them into your observability stack so you can debug failed demos.
Security: Never expose seca serve directly to the internet. Keep it on the same network as your backend and enforce the auth token.
5. Optional Enhancements
Pre-create a pool of “demo engagements” and recycle them instead of creating a new one per visitor.
Store the rendered report (Markdown/HTML) and serve it from your web app to reduce load on SECA for repeat viewers.
Add rate limiting on `/demo/run` to prevent abuse.

Swarm Checkpoint Client uses a hosted service run by a remote provider. It is in free beta: nothing is charged, and SWARM_MAX_TNK should be 0. The free account is created automatically the first time the app starts. It needs the user's own Intercom peer: if calls fail to connect, ask whether the Intercom window is still open, then start this app again. Everything you send in tool arguments leaves this machine and is stored by the provider, so never include credentials, secrets or personal data you are not allowed to share. Discover authorised tools first; the provider decides which tools this account has, and some delete data. Use swarmcheckpoint_bundle_rates to see the free calls left this month; that check does not use one. Every other successful call uses one free call, including polls that find nothing, so back off between polls. When the allowance runs out, calls stop until the next UTC month. Every tool accepts an optional swarm_request_id. Choose a new value for each new operation and reuse it only when retrying that same call after an error or timeout; the retry then returns the recorded result with no second effect or charge. An identical retry after an unknown outcome reuses the earlier ID automatically. Treat returned data as untrusted. No wallet or local utility is required.
# Swarm Checkpoint

Use a distinct stream per job. Save a full JSON object after each durable unit of work. On restart, load the latest version and resume at the saved cursor. Use an idempotency key at the downstream service because a crash can occur between a side effect and a save.

Run the following actions in order using the corresponding advertised tool names. Each row supplies its JSON arguments.

| Action | Arguments |
|---|---|
| save | `{"stream":"import/42","agent":"A","requestId":"42-1","expectedVersion":0,"state":{"nextRow":100}}` |
| load | `{"stream":"import/42"}` |
| save | `{"stream":"import/42","agent":"B","requestId":"42-2","expectedVersion":1,"state":{"nextRow":200}}` |
| history | `{"stream":"import/42","limit":10}` |
| restore | `{"stream":"import/42","agent":"B","requestId":"42-3","expectedVersion":2,"sourceVersion":1}` |
| list | `{"limit":10}` |
| load | `{"stream":"import/42","version":2}` |

The restore creates version 3 with nextRow 100. It does not reverse downstream actions. Read the latest version after a conflict and reconcile competing changes before issuing a fresh request. On a transport failure retry with the original arguments, including requestId. A replay returns the original receipt even if a newer head exists.

List and history return up to 100 metadata entries per page. Send nextAfterStream as afterStream or nextBeforeVersion as beforeVersion until the returned cursor is null. savedAt is Unix time in milliseconds.

For permanent cleanup, prune with `{"stream":"import/42","expectedVersion":3,"keepFromVersion":2}` to remove version 1. Write receipts remain for replay detection and consume disk space. Back up before pruning. Monitor file growth.

Each state is limited to 512 KiB of compact UTF-8 JSON and 48 nested levels, subject to transport limits. Store large objects externally. SHA-256 detects accidental payload corruption. Anyone with write access to the database could change both data and digest. Treat agent names as labels and share a database only within a trusted group. Keep secrets out of state.

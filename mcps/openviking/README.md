Search and manage Haszno development docs, memories, PR summaries, code digests, and lane summaries in the local OpenViking context database.

See [skills.md](skills.md) for credentials, tools, and the workspace URI layout.

## Setup and usage

The OpenViking MCP server connects Claude and Codex to the local Haszno
development context database over Streamable HTTP. The `core` profile pins it
so that smart-prune keeps it available.

Use the running `haszno-openviking` container at `http://127.0.0.1:1933/mcp/`.
Both clients use the fixed loopback URL: the root key must never travel over plaintext to
another host.

The server runs in trusted mode. Both clients send a bearer token from
`OPENVIKING_API_KEY` and set `X-OpenViking-Account` to `haszno-dev` and
`X-OpenViking-User` to `agent`. Add this line to the shell setup that runs Cue
to use an existing key or read `OV_ROOT_API_KEY` from the private env file.

```sh
export OPENVIKING_API_KEY="${OPENVIKING_API_KEY:-$(sed -n 's/^OV_ROOT_API_KEY=//p' "$HOME/.config/haszno/openviking.env")}"
```

The `/health` endpoint accepts an unauthenticated GET. Keep reads on the hot
path within three seconds. If the key is missing or the server is unavailable,
report it briefly and continue the user's task.

## Tools

| Tool | Purpose |
| --- | --- |
| `find` | Find semantically related context under a `target_uri`. |
| `search` | Search by query, with optional session context. |
| `read` | Read one or more files by URI. |
| `list` | List directory entries. |
| `tree` | Inspect the directory hierarchy. |
| `grep` | Match text within files under a URI. |
| `glob` | Match filenames under a URI. |
| `write` | Create, append to, or replace text at a URI. |
| `remember` | Queue messages for long-term memory extraction. |
| `add_resource` | Import a source into the resource index. |
| `forget` | Permanently delete a URI. Confirm the deletion with the user first. |
| `health` | Check server health through MCP. |

## Haszno development workspace

Use paths under `viking://resources/haszno-dev/` for the shared development
corpus. The `haszno` account holds the live product help docs. Keep development
writes in `haszno-dev`.

| Relative path | Content |
| --- | --- |
| `docs/<repo-relative-path>.md` | Repository docs, including `AGENTS.md`, `CLAUDE.md`, module instructions, and `SWARM_REQUESTS.md`. |
| `memory/<file>.md` | Agent memory files. |
| `prs/<number>.md` | Merged PR title, body, date, and changed top-level areas. |
| `code/<api\|web>/<dir>.md` | Per-folder code digests. |
| `lanes/<repo>/<branch>.md` | GitGuardex lane summaries written on finish. |

## Gotchas

- Scope `find` and `search` with `target_uri` alone. The server returns empty
  results with `context_type` set to `resource` or `memory`.
- When abstracts are empty, request `read_content: true` and use the content.
- Indexing can lag behind writes by about a minute.
- For direct HTTP checks in a context-mode session, run a Node script from a
  file. The hook blocks inline HTTP requests in Bash.

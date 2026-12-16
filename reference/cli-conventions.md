# starzero CLI conventions

The CLI documents itself. Discover commands with `--help` instead of guessing flags.

## Finding the right command

- `starzero --help` lists the command groups: `auth`, `credits`, `library`, `folder`, `media`, `search`, `workflow`, `podcast-clips`, `output`, `chat`, `artifact`, `skill`. `credits`, `help` and `upgrade` are single commands; `upgrade` is left alone (below).
- `starzero help <topic>` prints one of the CLI's own documents (the topics are listed at the end of `starzero --help`: billing, chats, conventions, environment, exit-codes, ids-and-links, login, moments, publishing, renders, skills, updating, upload, waiting, workflows); `starzero help "<what you want to do>"` prints the sections and the command help that match a question in words; `starzero help <command...>` is that command's help. The documents ship inside the binary and describe the installed version, so where one of them and a reference file here differ on a flag or a value, the CLI's text is current.
- `starzero <group> --help` lists the commands in a group, for example `starzero media --help`. `workflow` has two sub-groups, `template` and `instance`.
- `starzero <group> <command> --help` shows the flags, their defaults and value ranges, for example `starzero media upload --help`. Read it before the first use of a command in a session; the help is the source of truth for flags, and it matches the installed version even when this plugin is older.
- `--help` and `--version` need no API key and cost nothing.

## Global flags and environment

- The human output is the default and the cheaper one to read: tables with the id in the first column, `warning:` lines, and `hint (label): starzero ...` lines carrying the exact follow-up command. Read it as text. `--json` prints the full `data` object instead and exists for piping into other commands; reach for it only when a value is extracted mechanically (`jq` over ids, `processing` on `chat get`, a template's inputs from `describe`), since it is never smaller than the table and often much larger.
- `--print-traffic` logs request and response bodies to stderr, settings included. Reserve it for debugging a request with the user's agreement, and keep it out of shared transcripts.
- `STARZERO_API_KEY`, `STARZERO_CONFIG_DIR`: see `auth.md`.

## Output contract

In human mode the same facts appear as the table, then `warning: ...` lines, then `hint (label): command` lines. With `--json`, success on stdout:

```json
{ "ok": true, "data": <result>, "warnings": ["..."], "next": { "<label>": "starzero ..." } }
```

- `warnings` lists things that happened but did not stop the command. In human output, warnings and hints follow the result after two blank lines. Read it: `instance create` reports "variables were not validated" there, and the run has started anyway.
- `next` holds the exact follow-up commands (`watch`, `shareRun`, `url`, `share`). Run those verbatim instead of composing your own.

Error, on stderr:

```json
{ "ok": false, "code": "AUTH", "message": "...", "exitCode": 3, "hint": "...", "httpStatus": 401, "requestId": "..." }
```

An `INTERNAL` error adds `"reported": true` and `"eventId": "..."` when the CLI sent a crash report.

- `hint` is the recovery step in the CLI's own words. Relay it.
- `requestId` is what StarZero support needs for an API error. Include it when reporting a failure.

## Exit codes decide, stdout informs

| Code | Meaning | What to do |
| --- | --- | --- |
| 0 | success | continue |
| 1 | runtime or API error | read stderr; a cancelled run also ends here. `INTERNAL` is a bug in the CLI, reported by the CLI itself: relay the message and the event id; a re-run rarely helps. `FILE_ERROR` means the disk refused a read or write of the path it names. `CREDENTIALS_LOCKED` means another process held the login; run the command again. `RATE_LIMITED` means the server's request limit is spent: a limit that resets within a minute is waited out by the CLI first; past that, re-run when the hint says, and send a list of URLs as one `media import --items` file instead of one command per URL |
| 2 | usage error | fix the flags; `--help` shows the accepted values |
| 3 | browser login revoked or from a CLI before 0.16.0, no credential, bad credential, or missing scope | log in again (`auth.md`), then re-run |
| 4 | not found | check the id came from a list or view |
| 5 | refused before sending anything (credits, storage, invalid variables, a compaction with nothing new to compact, a write-only skill read back with `skill get` or `skill pull`: `SKILL_WRITE_ONLY`) | report the numbers; nothing was billed; `starzero credits` shows the balance; for `chat compact`, send a message first; for `SKILL_WRITE_ONLY`, tell the user, and an edit starts from the folder the skill was pushed from |
| 6 | the wait ended early: a watch gave up, or a request went unanswered | run the resume command from the hint; for `output render` the disconnect cancelled the render |
| 7 | partial success; details on stdout | inspect the status column or sessions table; retrying is a separate decision |
| 8 | conflict (local file exists, skill name taken, the agent busy with a message, server conflict) | choose another `--out`, or ask before `--force`; for `skill push`, ask before `--replace`; for `chat send` and `chat compact`, `chat get` until `processing` is false |
| 130 | interrupted | the run continues; the hint prints resume and cancel commands |

Read the exit code first. On 1, 6 and 7 the CLI can print a complete `{"ok": true, ...}` view on stdout (the partial result) while stderr carries the `{"ok": false, ...}` error. A parser that trusts `ok` on stdout alone misreports failures. A reader that closes the pipe early (`| head`, a pager) ends a succeeding command with exit 0 and cuts its output, so a command whose result matters runs unpiped.

Usage errors come in two forms: a rejected flag prints a plain `error: ...` line with no JSON, while an invalid value inside a handler (an id of the wrong shape, an empty `--query`) prints the JSON error envelope.

## Two commands behave differently

- `chat send` streams the reply as text and ends with a `[done in m:ss · N tool calls · C credits · N tokens in context]` footer (the JSON summary line carries the same as `context`); with `--json` it becomes one NDJSON event per tool call plus a summary line, which is more tokens for the same information. Stay in human mode unless piping. `chat send`, `chat get` and `chat compact` end with a `warning:` line and a `hint (compact): starzero chat compact <chatId>` when the server wants the chat compacted (`data.hints.shouldCompact` and `mustCompact` in `--json`, read `mustCompact` first since it implies the other, null on a `chat send` whose turn did not finish); a turn that failed for want of credits carries the server's code as `apiCode` in the `--json` error.
- `media upload --events` and `media watch --events` write NDJSON progress to stderr; `workflow instance watch --progress` writes plain lines to stderr. Stdout stays one document.
- A line `update: starzero X.Y.Z is available (...); run starzero upgrade` on stderr, before a command's output, means a newer CLI release exists than the one the plugin pins. The plugin moves its pin, and the checksums in its README, with its own updates: leave the line alone, run no `starzero upgrade` (it would replace the pinned binary in place with one the plugin did not pin), and read the output as usual.
- A line `warning: the login could not be renewed (...)` on stderr, printed even with `--json`, means the command ran on the token it has and the next command tries again.

## Shapes worth knowing

- Lists: `data` is `{ "items": [...], "total": n, "offset": n, "limit": n, "next": <offset or null> }`. `artifact list` uses a cursor: `{ "items": [...], "next": "<createdAt>:<id>" }`. `skill list` puts a bare array in `data`.
- Every 24-character hex id is validated locally before any request; a wrong shape is exit 2.
- The flags that take a JSON file (`--variables`, `--settings`, `--caption-params`, `--targets`, `--items`) read stdin when given `-`, as `--message-file` does.
- `--force` means overwrite a local file on `media download` and `media thumbnail`, and skip variable validation on `workflow instance create`. Decide it per command. `skill pull` takes no `--force`: it overwrites that skill's own files and touches nothing else in the folder.
- `--library` is required wherever it appears; there is no default library. List libraries or ask before choosing.
- The CLI has no delete commands. Deleting a library, media item, chat, run or skill happens in the StarZero app; say so when asked.
- Human tables put the id in the first column, print sizes in MB, durations as `m:ss`, timestamps as ISO-8601.

## Key hygiene

Reference the key only as the CLI reads it (its store or `STARZERO_API_KEY`). `auth status` is the one way to inspect it, and it prints the scopes and the source while keeping the key itself out of the output.

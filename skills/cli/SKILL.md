---
name: cli
description: 'Where the starzero CLI is and how it is run: the CLI is not on PATH; run it as $HOME/.starzero/bin/0.23.1/starzero, and /starzero:setup installs it there, after the user says yes, when it is missing. Use for any StarZero or starzero request that no other starzero skill covers, and before any bare `starzero` command, such as "which starzero version is installed", "list my libraries", "show my chats", "what can starzero do", or a starzero command the user names.'
---

# The starzero CLI

The plugin reaches StarZero through the `starzero` CLI. This skill says where it is; the other starzero skills carry the procedures for their jobs, and a request one of them covers (uploading, finding moments, a chat with the agent, a workflow run, clips, sharing a render, account skills, setup) goes to that skill.

## Where it is

- Every `starzero ...` command is run as `$HOME/.starzero/bin/0.23.1/starzero ...` (`starzero.exe` on Windows; `$STARZERO_CONFIG_DIR` replaces `$HOME/.starzero` when it is set). Nothing puts it on PATH, so a bare `starzero` fails, and a `starzero` found elsewhere on the machine is another install, not the plugin's.
- When that file is missing, the user installs it: `/starzero:setup` shows the one-time step under "Install the CLI" in `${CLAUDE_PLUGIN_ROOT}/README.md`, which pins the version and the checksum of each release asset, and runs it after their yes; or they run that step in their own terminal. The plugin itself holds no program, and the skills download nothing on their own.
- A command meant for the user's own terminal carries that absolute path.
- `starzero upgrade` and the `update:` line on stderr are left alone: the plugin pins the version and the checksum of each release asset, an in-place upgrade would put a binary the plugin did not pin into the version folder, and a newer CLI arrives with a plugin update.
- `starzero help "<what you want to do>"` finds the flow and the command in the CLI's own documents, and `starzero help <topic>` prints one whole document (the topics end `starzero --help`); that is the answer to "what can starzero do". `starzero --help` lists the command groups; `starzero <group> --help` lists each group's commands. `${CLAUDE_PLUGIN_ROOT}/reference/cli-conventions.md` explains exit codes and output shapes: exit codes decide, stdout informs.

## Login

- Exit 3 from any command means the browser login was revoked or comes from a CLI before 0.16.0, or the credential is missing, invalid or lacks a scope. Log in again by the procedure in `${CLAUDE_PLUGIN_ROOT}/reference/auth.md` ("Logging in from a skill"), then re-run the command; when that fails, the user runs `/starzero:setup`.
- The plugin's StarZero MCP connector is a separate, optional route with its own sign-in, for claude.ai chat where there is no shell. It being unauthenticated says nothing about the CLI: the CLI and the skills work without it.

## Billing

Some commands spend credits. Read `${CLAUDE_PLUGIN_ROOT}/reference/credits.md` before the first command that bills, and ask the question it describes.

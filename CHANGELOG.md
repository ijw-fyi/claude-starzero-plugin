# Changelog

## 0.9.10

- Hook event names and the name of Claude's instructions file no longer appear anywhere in the
  plugin, the changelog's history included: the Claude plugin directory flags those words
  wherever they stand. Nothing the plugin does changes.

## 0.9.9

- CLI 0.23.1 (from 0.18.0): the install step in the README pins the new version and its four
  sums. What the skills say changes with it:
  - `starzero help` answers a question in words, prints one of the CLI's own documents, or a
    command's help; the cli skill sends "what can starzero do" there.
  - `starzero upgrade` exists and the daily `update:` line now names it; the skills leave both
    alone, since the plugin pins the version and the checksums.
  - `media import --items <file>` takes a saved `media resolve --json` output or a JSON file of
    items, so a long list goes in one command; `media resolve` hands back that form past ten
    URLs. A rate-limited request is waited out for up to a minute, then exits 1 `RATE_LIMITED`.
  - `output share` links last 31 days by default and at most; `artifact url` prints a public
    link with no expiry.
  - `chat create --settings <file>` runs one chat on its own settings, and `chat settings` shows
    the account's in that shape.
  - Write-only skills: `write-only: true` in the frontmatter; `skill get` and `skill pull` of one
    exit 5 `SKILL_WRITE_ONLY`.
  - The flags that take a JSON file read stdin when given `-`.

## 0.9.8

- The plugin ships no image. The Claude plugin directory keeps an update's images as they were in
  the live version or wants them all gone, and the live version's icon is an SVG the directory no
  longer accepts, so the icon file is removed; the listing's icon is set in the directory itself.

## 0.9.7

- Installing the CLI is a one-time step you start. The Claude plugin directory refused 0.9.6
  because the skills downloaded and ran the CLI on their own, checked against a sums file fetched
  at the same time. The README's "Install the CLI" section now carries the commands, with the
  version and the SHA-256 sum of each release asset pinned in the plugin; you run them in your
  terminal, or `/starzero:setup` shows them and runs them after your yes. The other skills download
  nothing: when the CLI is missing they ask you to run that step and stop. CI checks the pinned
  sums against the release and runs the README's step.

## 0.9.6

- The plugin no longer describes or briefs AI-generated media. The Claude plugin directory refused
  0.9.5 under its rule against software that generates video, images or audio with AI models, and
  the chat skill told Claude what to ask the StarZero agent for: text-to-video clips, generated
  images, voiceover, music and sound effects. Those passages are gone from the chat skill, the
  README, `reference/renders.md` and `reference/graphics.md`; the chat skill covers edits of library
  footage, treatments, captions, the graphics Claude designs itself, brand kits and library-wide
  analysis. The podcast-clips skill no longer lists `--music`. The agent itself is unchanged; a
  brief of your own words still reaches it as before.

## 0.9.5

- The plugin ships no program. The Claude plugin directory accepts a script, or any file that is
  not Markdown, text, JSON, YAML or an image, only from a Verified organization, and it refused
  0.9.4 for the launcher. `scripts/starzero`, `scripts/ensure-tools`, the version pin file and the
  tests are gone. `reference/install.md` says where the CLI lives
  (`~/.starzero/bin/0.18.0/starzero`) and carries the download the skills run when it is missing:
  the release asset for the machine, checked against the release's `SHA256SUMS`, unpacked into the
  version folder. Every skill names that path instead of the launcher.
- ffprobe is no longer downloaded. Setup asks for it as an optional install, with the package
  manager's line for the system; uploads work without it, unestimated.
- A version folder from an earlier plugin under `~/.starzero/bin/` is yours to
  delete.

## 0.9.4

- The plugin pins CLI 0.18.0. A login without a browser (`starzero auth login --no-browser`) now
  ends on a page that shows a sign-in code with a Copy button, and `starzero auth login --code
  <code>` finishes it; the callback page that could not load, and `--callback`, are gone. The code
  is spent on first use and redeemed only with the verifier kept by the machine that ran
  `--no-browser`, so the user pasting it into the chat of the agent that started the login is the
  intended use. The auth reference and the setup skill say that, and what each refusal of `--code`
  means. A `--no-browser` login started with the previous CLI is refused as
  `PENDING_LOGIN_UNREADABLE`; running `--no-browser` again replaces it.

## 0.9.3

- Shade is gone: the storage-providers skill, `scripts/shade`, its reference and tests. This
  plugin covers StarZero alone; a third-party service brings its own limitations, and those are
  not this plugin's to cover. Shade stays as one of the URL kinds `starzero media import` accepts,
  since StarZero's server does that fetch. The plugin removes nothing from your machine: a Shade
  key stored by the old script sits in `~/.starzero/shade-credentials` (or under
  `$STARZERO_CONFIG_DIR`), yours to delete, and rclone and jq were yours to begin with.

## 0.9.2

- The session-start hook is gone. The Claude plugin directory accepts a hook of type `command` only
  from a Verified organization, and StarZero is not one yet, so the directory refused 0.9.1. The
  plugin ships no hooks: nothing goes on PATH and nothing prints at session start.
- A `cli` skill takes over what the hook's line said. Its description, which Claude sees in every
  session, says the CLI is not on PATH and the plugin's launcher runs it, and catches any StarZero
  request the other skills leave open; its body gives the launcher's path, `--help`, the exit 3
  login procedure, and that the unauthenticated connector does not affect the CLI. In a hookless
  session without it, Claude ran a bare `starzero` and found whatever the machine had; with it,
  Claude loaded the skill first and ran the launcher by path.
- `test/session-start.sh` is gone with the hook.

## 0.9.1

- The chat skill says how soon a compaction is due once the server advises one: the context figure
  in the `chat send` footer on the turn the warning first appeared marks the threshold, a chat a
  quarter past it can wait a turn or two for a clean checkpoint, and at about double it the first
  checkpoint is taken and the next messages are shaped so one comes soon.

## 0.9.0

- The plugin pins CLI 0.17.1. A chat's history can now be folded into one summary the agent reads
  from then on (`starzero chat compact`, billed like a turn), and the server says when: `chat send`
  and `chat get` print a warning with the command when the agent is losing track of earlier
  details, or when one more reply no longer fits. The chat skill runs the compaction right before
  the next message, with no question of its own, since one compaction costs less than the bloated
  history it replaces on every later turn; when the server only advises it, the skill waits for a
  checkpoint, where the project timeline, renders and artifacts already hold everything that
  matters. `credits.md` names that one unasked command, `waiting.md` and `cli-conventions.md` cover
  its exit codes and the hints.

## 0.8.0

- The plugin pins CLI 0.16.0, and a browser login now renews itself, so a long chat turn no longer
  dies on an expired login and the routine log-in every 5 days is gone. A browser login made
  before this version reads as not logged in: the first command asks for one more login, and any
  skill can run it. A stored API key keeps working.
- `starzero auth logout` now ends the whole login on the server, a chat turn running on it
  included, and a login belongs to one machine: a copy of the credentials file used elsewhere gets
  it revoked on both. `reference/auth.md`, the setup skill and the exit 3 lines of every skill
  follow.
- New skill, `starzero-skills`: lists and reads the skills on a StarZero account, drafts a new one,
  shows every file before a push, pulls one to disk and marks one important. These are skills for
  the StarZero agent, separate from Claude's own. The chat skill says that a `/name` in a message
  loads one.
- The session-start line says a login is stored, and leaves out that the CLI is logged in, which it
  cannot know from the file alone.
- The exit code notes cover `FILE_ERROR`, `CREDENTIALS_LOCKED`, the renewal warning and a pipe closed
  early, which ends a succeeding command with exit 0.

## 0.7.10

- The chat skill follows the agent's new limits: a colour grade, a rotation, a speed ramp, a blur
  over a fixed region and EQ on the footage's sound are now treatments the agent's designer builds
  as a clip from the footage (captions skip such a clip), a dissolve or wipe is a designed overlay
  across the cut, and a speed change keeps pitch. The cannot-do line is down to reverse playback,
  pitch shift, stabilisation, denoising, tracking, loudness measurement and encoder settings.

## 0.7.9

- Version bump only. 0.7.8 was tagged twice with different descriptions in the chat skill; this
  release carries the wording of the second tag so an installed 0.7.8 moves to one known state.

## 0.7.8

- The chat skill's description says that Claude cannot do any of what the agent does from its shell,
  so the contrast is in front of the trigger decision as well as in the body.

## 0.7.7

- The chat skill describes the StarZero agent as the producer it is: it plans a multi-step job,
  hands research to specialist helpers in parallel, keeps the project across turns, lints every
  change for cut-off words, flash frames, overlapping speech and overlay collisions, and looks at
  its own render. The new "What the agent is" section says what a shell lacks (word timings,
  speaker detection, lint, a view of the output) and that the brief carries the goal rather than
  pre-chewed steps or clip picks. Brand kits saved in the app, applied by name in a chat, join the
  capability list. The description is shorter, carries the same framing, and its examples read as
  briefs rather than single edits; the README's chat row agrees.

## 0.7.6

- CLI pinned at 0.14.0 (from 0.12.2). `artifact upload <path...>` puts files on the account as
  artifacts without a message or credits, and `chat send --artifact` attaches any key the account
  can see (another chat's, an upload's, a shared one), which the chat skill, graphics.md and
  ids-and-links.md now say; the exit 4 row no longer claims the key must belong to the chat. A
  `chat send` whose request never gets an answer exits 6, which waiting.md names next to the
  silence case. A watch that gives up says why in its message, and `media download` and
  `media thumbnail` refuse an existing file before fetching anything.

## 0.7.5

- chat: the agent separates a clip's audio into a vocals track and a background track, each with its
  own volume, and on request enhances the vocals by removing echo, room sound and leftover noise,
  billed on top. The skill said "noise reduction" was impossible; it now says EQ and other noise
  reduction are, and the vocal enhancement is not.

## 0.7.4

- CLI pinned at 0.12.2: `search transcript` and `search visual` work again (the API had stopped
  accepting a field the CLI always sent, so find-moments failed on every search), and
  `artifact url`, `chat send --artifact` and `artifact list --type` accept `motion-graphics`
  keys, which renders.md now lists among the artifact types.

## 0.7.3

- CLI pinned at 0.12.1: `media resolve <url>` lists the videos behind a playlist, channel or
  folder share on the server, without importing or billing, and with `--library` leaves out what
  the library already holds. ingest-media uses it in place of `yt-dlp`, after the library is
  picked, with `--json` and in the background; the plugin no longer runs anything on the user's
  machine to read a list page, and the README says so. A YouTube `watch` link with `list=`
  resolves to the whole playlist, so the skill still sends the bare video URL when the user means
  the one video. The CLI also checks once a day for a newer release and prints one `update:` line
  on stderr until the pin moves; cli-conventions tells Claude to leave the line alone, and the
  README discloses the request, the cache file and the opt-outs.

## 0.7.2

- CLI pinned at 0.11.0: `workflow instance get <id> --library --media` resolves a run's library
  (name, size) and its selected media (name, status, duration, origin) next to the unchanged ids,
  one assets call for the library and one per media; a deleted input is a warning and a
  whole-library run has an empty `media` list. share-render, run-workflow and podcast-clips use it
  for "which media did this run use", not on every view. `media get` and `media list --json` carry
  `origin` (`upload`, or the platform and URL an import came from), which upload.md and
  ingest-media name. `artifact list` no longer fails on an artifact that belongs to the account
  rather than a chat (`chatId` null, `CHAT` column `-`), and human output sets warnings and hints
  off from the result by two blank lines.
- The session-start hook speaks every session, not only without a login: with one stored it says
  the starzero CLI is logged in and is the route to StarZero, without one it points at
  `/starzero:setup`, and in both cases it says the bundled StarZero connector is a separate,
  optional route. Claude Code reports that connector as unauthenticated until it is connected, and
  Claude was taking that as StarZero being unavailable and skipping the CLI.

## 0.7.1

- CLI pinned at 0.10.0: `starzero workflow instance share <instanceId>` makes a run's outputs
  public at `https://share.starzero.ai/i/<instanceId>` with no expiry, and `--off` takes the page
  back. Every instance view shows `shared` and `sharePage`, and a finished unshared run with outputs
  carries a `next.shareRun` hint. The share-render skill makes it the route for "share the run" and
  "share the clips" (podcast runs included), keeps `output share` for one render or an expiring
  link, and reports that the page is public until `--off`; run-workflow and podcast-clips hand the
  `next.shareRun` command back with the others. `renders.md`, `ids-and-links.md` and
  `cli-conventions.md` gain the run page.

## 0.7.0

- A `storage-providers` skill moves files between a StarZero library and an external storage
  provider, starting with Shade (shade.inc), in both directions: a render or original goes from
  `output url` or `media download` through a temporary folder into a Shade drive, and a drive file
  comes into a library as a signed URL for `media import`, which the StarZero server fetches
  straight from Shade (the faster route), or through `ingest-media`'s upload path as the fallback. Shade's connector and SDK cannot upload, so the bytes go through rclone's
  native Shade backend and the listing through Shade's REST API.
- `scripts/shade`: `login`, `logout`, `status`, `workspaces`, `drives`, `ls`, `upload`,
  `download`, `url`. The Shade key lives in `~/.starzero/shade-credentials` (0600) or
  `SHADE_API_KEY`, reaches curl through stdin and rclone through the environment, and appears on no
  command line; no `rclone.conf` is read or written. Transfers are verified by size (Shade keeps
  no hashes); an existing destination is refused until `--force`; nothing deletes, trashes or
  syncs. Runs under Git Bash on Windows, where the credentials mode check is skipped as the CLI
  does. Exit codes follow the CLI table, with rclone's own codes mapped so a 3 always means the
  key. `test/shade.sh` runs it offline against fake `curl` and `rclone`; `test/shade-live.sh` is
  the opt-in live run against a real account (a stored key, rclone, jq and the network; CI skips
  it), with `--roundtrip` to download a drive file, re-upload it and compare the bytes.
- The user installs rclone (1.73 or newer) and jq; the plugin downloads nothing for Shade, and
  `shade status` prints the install hint. `reference/providers/shade.md` is the Shade document:
  tools, the key, ids and paths, the subcommands, and what stays in the Shade app. README
  discloses the two Shade hosts, the object-storage host behind Shade's presigned URLs, and the
  credential file.
- The chat skill says what `--content` is for: a handful of named items, up to about ten. A chat
  without it covers the whole library, and a wider selection goes into the brief as a filter
  ("only the customer interviews") rather than as a list of hundreds of media ids.

## 0.6.3

- An edit of a video in a library goes through the chat skill: its description now carries the phrases an
  edit request uses ("trim this to 60 seconds", "make it 9:16", "add captions", "add a
  lower-third") and the skill says why a local tool on a downloaded file is the wrong route (word
  timings, speaker-following reframe, caption presets, the agent's checks). find-moments says its
  render is a preview and its download is for the user's own use.
- Designed graphics are made in the session and placed by the agent: `reference/graphics.md`
  covers the two file forms (SVG with a viewBox and fonts by URL, or an H.264 MP4), one element per
  file under 25 MiB, one `chat send --file` turn with a placement brief that asks the agent to
  place the files as they are. Captions and plain on-screen text stay with the agent.

## 0.6.2

- A session-start hook: the plugin's `scripts` folder goes on the PATH of the session's Bash
  commands, so `starzero` typed bare runs the launcher; and when no credential is stored
  (`~/.starzero/credentials` or `STARZERO_API_KEY`), Claude is told at the start of the session to
  run `/starzero:setup` before the first StarZero request. It reads that one fact and nothing
  else, and is silent once logged in. `test/session-start.sh` covers it.
- README: a "Before you start" section, since the directory shows the README as the listing text
  and nothing said an account and a plan with credits come first.

## 0.6.1

- CLI pinned at 0.9.0: `starzero media import` creates media from video URLs (YouTube, Google
  Drive, Frame.io, Facebook and many more); the server fetches the videos. The
  `ingest-media` skill takes URLs next to files: a playlist, channel or folder page is expanded
  into video URLs first (with `yt-dlp` when the machine has it, otherwise by asking), the list and
  its count are shown before anything is sent, and the billing question says the import is
  unestimated, since the server checks credits and storage itself and refuses a batch it cannot
  cover. `upload.md` gains the import section; `credits.md`, `auth.md` and `ids-and-links.md`
  gain the `media import` rows.

## 0.6.0

- CLI pinned at 0.8.0: the credential lives in `~/.starzero/credentials` (mode 0600) on every
  platform; the OS keychain is no longer used, which ends the macOS password prompt on every
  command. A login made with an earlier CLI is not read: the first command that needs the login
  after this update exits 3 and any skill logs you in again, once. The README says how to delete the old
  keychain item by hand.
- The launcher no longer sets `STARZERO_KEYRING`; the CLI ignores it. `KEYCHAIN_UNAVAILABLE` is
  gone from the skills and `auth.md`.
- The marketplace description matches the plugin's, and `scripts/check-versions.sh` checks it.

## 0.5.0

- The StarZero connector, StarZero's remote MCP server at `https://mcp.starzero.ai/mcp`, is
  bundled in `.mcp.json`. It is the route on claude.ai chat, where there is no shell. Routing is by
  surface: with a shell the skills use the CLI and the connector stays disconnected, so each
  session has one login; without one the connector's own instructions carry the procedure. Setup
  says so on both routes.
- Long commands (`chat send`, the watches, `output render`, `auth login`) run in the background,
  with no cap set by the skills.
- CLI pinned at 0.7.0: a crash of the CLI is reported to StarZero's Sentry project with the event
  id printed (README says what is sent and how to turn it off; `cli-conventions.md` carries the
  `reported` and `eventId` fields); the `chat send` footer and JSON summary carry the chat's
  context size after the turn.

## 0.4.1

- Chat skill: what the StarZero agent can make, beyond cuts of library footage: deep analysis
  across a whole library, generated video, animated graphics, voiceover, music, sound effects,
  images, captions and reports, with its limits. Through the CLI these run on a brief alone, since
  chats open with the gated tools pre-approved.

## 0.4.0

- CLI pinned at 0.6.1: `starzero auth login` logs in through the browser and stores a 5-day token
  in the OS credential store; `--no-browser` prints a URL and `--callback` finishes the login on
  machines without a browser; `auth logout` revokes the token.
- Setup logs the user in through the browser on every surface. No key is pasted into the chat and
  no plugin option is asked for; the `api_key` option and the session-start hook are gone, so the
  plugin ships no hooks. The skills call the launcher by path.
- Every skill logs in again on exit 3, since a browser token expires; `auth.md` carries the one
  procedure for both routes.
- The launcher selects file mode (`STARZERO_KEYRING=0`) when a credentials file exists, so a login
  on a machine without a keychain is found by every later command.
- README section on what the plugin downloads, runs and contacts.

## 0.3.0

- Confirmation before a billed command is a question in words, which the user can waive for the
  session ("go ahead without asking") or permanently from the user's own instructions file for Claude. The tool-call hook that
  forced a yes/no box on every billed command is gone, and with it the `confirm_billed_commands`
  option; the box had no "always allow" and could not be waived.
- The session-start hook is the only hook left: it puts the CLI on PATH and hands over the key.
- CLI pinned at 0.5.3: `media upload` waits for the finish call as long as the server takes, and a
  file that fails after its record was created keeps its media id in the row.

## 0.2.0

- CLI pinned at 0.5.2: `starzero credits` for the balance, plan and credit notes; `output render`
  for temporary renders of search moments; no wait has a default limit.
- One confirmation per billed command, through the permission prompt, with the cost and balance
  in its title. Skills no longer ask in words as well.
- Human CLI output by default; `--json` only where a value is read mechanically.
- Chat skill: one chat per task, the agent fans out over the library itself; `--tools` and
  `--timeout` left off.
- Run skills: one workflow or podcast run at a time, since runs draw on the same balance.
- Setup on Cowork: paste the key in the chat; it is stored in the OS credential store.
- Skills name the launcher path as a fallback when `starzero` is not on PATH.

## 0.1.0

First release, never published.

- Seven skills: `setup`, `ingest-media`, `find-moments`, `run-workflow`, `podcast-clips`, `chat`,
  `share-render`, each driving the `starzero` CLI and citing the shared notes in `reference/`.
- Launcher that installs the pinned CLI (0.5.0) on first use from
  `ijw-fyi/starzero-cli-releases`, verified against its `SHA256SUMS`.
- `ensure-tools ffprobe`: a verified LGPL ffprobe next to the CLI on Linux and Windows; Homebrew
  guidance on macOS.
- session-start hook that puts the CLI on PATH and hands the API key option to the CLI.
- tool-call hook that asks before commands that spend credits; `confirm_billed_commands` option
  to turn it off.

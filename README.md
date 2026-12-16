# StarZero plugin for Claude Code

Upload media to StarZero or import it from video URLs, search transcripts and what is on screen,
run workflow templates, cut podcast clips, chat with the StarZero agent, and share runs and renders, from
Claude Code, Cowork and claude.ai chat. Where there is a shell, the plugin drives the
[`starzero` command-line tool](https://github.com/ijw-fyi/starzero-cli-releases), which you
install once with the step below; on claude.ai chat it offers the StarZero connector, a remote MCP server with the same
API as tools.

## Before you start

You need a StarZero account: sign up at https://app.starzero.ai. Everything that bills (uploads,
imports, workflow and podcast runs, chat turns and compactions, clean renders) draws on the credits of your plan,
so pick one in the app before the first of those; listing and inspecting what you already have
needs no credits. Claude Code is the surface this README describes; Cowork and claude.ai chat are
covered under "Other surfaces" below.

## Install

```sh
claude plugin marketplace add ijw-fyi/claude-starzero-plugin
claude plugin install starzero@starzero
```

## Install the CLI

The plugin ships no program. The `starzero` CLI is one binary published at
[ijw-fyi/starzero-cli-releases](https://github.com/ijw-fyi/starzero-cli-releases), and this is the
one-time step that installs it. The plugin pins version 0.23.1 and the SHA-256 sum of each release
asset, both written in the commands below; a plugin update that moves the pin asks you to run the
step again for the new version. Run the commands in your terminal (Git Bash on Windows), or run
`/starzero:setup` in Claude Code, which shows you these same commands and runs them after your yes.
The skills never download anything on their own.

```sh
v=0.23.1; base="https://github.com/ijw-fyi/starzero-cli-releases/releases/download/v$v"
dir="${STARZERO_CONFIG_DIR:-$HOME/.starzero}/bin/$v"
case "$(uname -s)-$(uname -m)" in
  Linux-x86_64) asset=starzero-linux-x64.tar.gz; sum=9bdfd86ae2b48f2d388b7b7afda1f21584bd7f1175ca7d2029bc7ea8f4aea03f ;;
  Linux-aarch64|Linux-arm64) asset=starzero-linux-arm64.tar.gz; sum=a49aaca71b4a550de764b958222d19fd7f15c17210eeba829baf0f9f7ccec403 ;;
  Darwin-arm64) asset=starzero-darwin-arm64.tar.gz; sum=cfefeaf44372a21753b60c5e8ce65d886c32187d13333ee9ddfcdc505efe6cf5 ;;
  MINGW*|MSYS*|CYGWIN*) asset=starzero-windows-x64.zip; sum=7ac5f2971a6dffc1f7fc2b26f4b53819c171ce8805f421c8994d5895a02b5b7a ;;
  *) echo "starzero has no build for $(uname -s)-$(uname -m)"; false ;;
esac \
&& tmp=$(mktemp -d) \
&& curl -fsSL --retry 3 -o "$tmp/$asset" "$base/$asset" \
&& echo "$sum  $tmp/$asset" | if command -v sha256sum >/dev/null; then sha256sum -c -; else shasum -a 256 -c -; fi \
&& mkdir -p "$dir" \
&& case "$asset" in *.zip) unzip -qo "$tmp/$asset" -d "$dir" || tar -xf "$tmp/$asset" -C "$dir" ;; *) tar -xzf "$tmp/$asset" -C "$dir" ;; esac \
&& chmod +x "$dir"/starzero* && rm -rf "$tmp" && "$dir/starzero" --version
```

The commands download the release asset for your machine, about 40 MB, from GitHub, check it
against the pinned sum, unpack it into `~/.starzero/bin/0.23.1/` (`$STARZERO_CONFIG_DIR/bin/0.23.1/`
when that variable is set) and print the version. A failed step names the URL or the file, and
nothing is installed. The CLI is not put on PATH: the skills run it by that path, and a `starzero`
found elsewhere on your machine is another install. A version folder left by an earlier plugin
stays until you delete it.

Then, in a Claude Code session:

```
/starzero:setup
```

Asking for a StarZero job straight away works too once the CLI is installed: the skill that takes
it logs you in when needed. Without the CLI, it asks you to run the step above and stops.

Setup checks the CLI (and offers the install step above when it is missing), asks you to install
`ffprobe` if you want upload estimates, then logs you in: a browser tab opens on the StarZero login page, and the CLI stores the resulting token in
`~/.starzero/credentials`, owner-only. Nothing is pasted into the chat. A browser login renews itself; any
skill logs you in again if it ever ends, and a login made with a CLI before 0.16.0 asks for that once.
On a machine without a browser, setup gives you a URL to open on any device and asks for the
sign-in code the page you log in on shows. An API key from
https://app.starzero.ai/settings/api-keys works too (`starzero auth login --api-key`), for example
in a cloud session where `STARZERO_API_KEY` is set as an environment variable.

ffprobe is optional: it powers the credit estimate before uploads and checks a graphic rendered as
MP4 before it is handed over. Setup shows the install line for your system (`brew install ffmpeg`
on macOS).

## What you can ask for

| Skill | Ask for things like |
| --- | --- |
| `starzero:ingest-media` | "upload these recordings to my Interviews library and tell me when they are searchable", "add this YouTube playlist to the library" |
| `starzero:find-moments` | "find where they talk about pricing", "which clip shows the whiteboard", "compile those moments into one preview" |
| `starzero:run-workflow` | "run the highlights template on last week's uploads" |
| `starzero:podcast-clips` | "cut this episode into five vertical clips with captions" |
| `starzero:chat` | "trim this interview to 60 seconds, 9:16, with captions", "add a lower-third with her name", "remove the echo from his voice", "ask the StarZero agent to make a two-minute recap of this library", "find every product mention across all interviews", "make an animated intro for this episode" (an edit of library video goes through the agent, a producer that plans the job, works across the whole library in one chat, and checks its own cut before rendering; Claude makes the designed graphics itself and hands them over for placement) |
| `starzero:share-render` | "share the run", "give me a link to the video", "download the output" |
| `starzero:starzero-skills` | "save this as a StarZero skill", "show my StarZero skills", "pull my cold-open skill" (skills for the StarZero agent, separate from Claude's own) |
| `starzero:setup` | install, log in, check scopes (you run this one yourself) |
| `starzero:cli` | anything else that names StarZero or the CLI: "which starzero version is installed", "list my libraries", "what can starzero do" (where the CLI is and how it runs; the other skills carry the procedures) |

Skills trigger on their own from what you say; `/starzero:<skill>` runs one directly.

## Credits and confirmation

Uploads, imports from video URLs, workflow runs, podcast clip runs, chat turns, chat compactions
and clean (`--no-watermark`) renders spend StarZero credits. Before each one, Claude states what the command
bills and your balance (uploads show the dry-run estimate, for example "about 48 credits, of
12,400 left"; imports have no estimate, and the server refuses a batch it cannot cover before
billing anything) and asks whether to go ahead. To skip the question, say so ("go ahead without
asking") and it stays skipped for the rest of the session; a line in your own instructions file for Claude
makes that permanent. Claude still tells you the cost
before each billed command, and still asks about decisions that change what runs, such as
starting a second run while one is active. One billed step gets no question of its own: when a
chat with the StarZero agent has grown so far that the server asks for its history to be folded
into a summary, Claude folds it right before your next message, billed like one turn, and tells
you in that message's confirmation. A bloated history is billed on every turn after it, so this
saves credits on net. When the server merely advises it, Claude waits for a point where the
project timeline, renders and artifacts already hold everything that matters.

## What the plugin downloads, runs and contacts

- The `starzero` CLI, about 40 MB, from
  [ijw-fyi/starzero-cli-releases](https://github.com/ijw-fyi/starzero-cli-releases) on GitHub, at
  the version and SHA-256 sums pinned under "Install the CLI" above, in the one-time step you
  start. The plugin ships no program and the skills download nothing. It is stored in
  `~/.starzero/bin/<version>/` (or `$STARZERO_CONFIG_DIR/bin/<version>/`). A plugin update may
  move the pin, and the step is then run again.
- Nothing else. `ffprobe` is optional and yours to install with your package manager; setup shows
  the line for your system.
- Hosts contacted: `github.com` and its release downloads for the CLI; StarZero's own API
  (`api.starzero.ai`) and app (`app.starzero.ai`) for everything the skills do; `mcp.starzero.ai`
  only where the connector is used. Your StarZero credential is sent only to StarZero. A playlist, channel or
  folder URL you hand the plugin is listed by StarZero's server (`starzero media resolve`), as the
  videos themselves are fetched by StarZero's servers; nothing about the page is fetched from your
  machine.
- On a crash of the CLI itself (an `INTERNAL` error, a bug), the CLI sends one report to StarZero's
  Sentry project (`ingest.us.sentry.io`): the error message, the command name, the CLI version,
  the platform and which kind of credential was in use; never your arguments, files, keys or
  tokens. It prints the report's event id. `DO_NOT_TRACK=1` or an empty `STARZERO_SENTRY_DSN=`
  in your environment turns it off.
- Once a day, before a command runs, the CLI asks GitHub's releases page for the newest
  `starzero` release (one request) and notes the answer in `~/.starzero/update-check.json`. When
  the pinned version is behind, it prints one `update:` line on stderr that ends in `run starzero
  upgrade`; Claude is told to leave that line alone and run no upgrade, since a plugin update
  moves the pin and the sums together, and an in-place upgrade would put a binary this README
  does not pin into the version folder. `DO_NOT_TRACK=1`, or a set `CI`, turns
  the check off; `--help` and `--version` never check.
- Your StarZero credential lives in `~/.starzero/credentials` (or under `$STARZERO_CONFIG_DIR`), one line
  with mode 0600, on every platform; on macOS and Linux the CLI refuses the file when other users
  can read it. `starzero auth logout` removes it and ends a browser login on the server, a chat turn running on
  it included. A warning that the revocation failed means the login stays valid on the server, and a login from before 0.16.0 is removed from this machine only.
  A browser login belongs to one machine: log in on each, or share access with an API
  key. CLI versions
  before 0.8.0 used the OS keychain, and the CLI leaves that item alone: to remove it, delete the
  `starzero-cli` item in Keychain Access (macOS) or the generic credential whose name contains
  `starzero-cli` in Credential Manager (Windows). The connector's sign-in token is separate and
  lives where your MCP client keeps such tokens: Claude Code's credential store, or claude.ai for
  chat; disconnecting the connector there ends it.
- No hooks and no scripts: nothing runs at session start or around a tool call, nothing goes on
  PATH, and the plugin folder holds no program. The skills run the CLI by its path under
  `~/.starzero/bin/`, and the `starzero:cli` skill tells Claude where it is for any StarZero
  request the other skills leave open. Nothing is installed until the first command runs. No plugin options. It bundles
  one remote MCP server, the StarZero connector at `https://mcp.starzero.ai/mcp`, described below;
  no local MCP server.

## The StarZero connector

The plugin bundles StarZero's remote MCP server as a connector. It exposes the same API as tools
(libraries, media, search, workflows, podcast clips, renders, chats, artifacts), signs you in
through your browser when you connect it, and carries its own instructions for the model. It is
the route for claude.ai chat, where there is no shell.

One login per surface: with a shell, the skills use the CLI and its login, and the connector stays
disconnected. Claude Code lists it under `/mcp` as `plugin:starzero:starzero` with "needs
authentication"; that is expected, and connecting it there is harmless but gives you a second
login to the same account. On claude.ai chat, connect it from the plugin's Connectors tab.

The same server is also listed on its own in the claude.ai directory. When your account already
has that connector, Claude Code hides the plugin's copy rather than loading the same tools twice.
On claude.ai chat, if both appear, connect one; both carry the same tools.

## Other surfaces

- **Cowork**: the plugin installs and the skills work when the session runs on your computer;
  the browser login works the same way there. The connector shows on the plugin's Connectors tab
  and is optional, since the skills use the CLI.
- **Claude Code cloud sessions** (claude.ai/code): plugins are not loaded there. Install the CLI
  in the environment's setup script and set `STARZERO_API_KEY` as an environment variable or API
  credential; the CLI reads it first.
- **claude.ai chat**: no shell, so the skills' commands cannot run; the StarZero connector is
  the route, and the model follows the connector's instructions there.

## Development

```sh
claude --plugin-dir .          # load the working tree for one session
# Opening this repo in Claude Code also offers `.mcp.json` as a project MCP server; approve or skip it.
claude plugin validate . --strict
```

CI (`.github/workflows/ci.yml`) validates the manifests, checks that the tree holds no script or
file type the plugin directory refuses, that the skills name the CLI version `reference/install.md`
pins, that the sums pinned under "Install the CLI" are the ones in the release's `SHA256SUMS`, and
runs the README's install step in a temp HOME.

Bumping the CLI: change the version in `reference/install.md` and in the README's install step,
with the four sums from the new release's `SHA256SUMS`, and in every skill's prerequisites line, run the installed CLI's `--help` to review new commands, update the
skills and `reference/` docs that mention them, bump the plugin version in both manifests, add a
CHANGELOG entry, tag `vX.Y.Z`.

## License

MIT. The `starzero` CLI is installed by you, under its own licence.

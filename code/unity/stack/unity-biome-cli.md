---
version: 1.0.0
---

# Unity Biome CLI

> **Scope**: Operating the Unity Editor through the command line of Unity Biome MCP (`ubiome`, v3.0.3) — addressing the editor of this project by port, the 48 tools that exist only in the MCP server, reading every outcome from text, and the compile, test, console, scenario, batch, reference and screenshot procedures of the command-line path, with the domain pages of the Unity Biome MCP rule
> **Load when**: running `ubiome` or `unity-biome-mcp` with a subcommand from a shell, choosing the port of the editor of this project, reading an answer of the Biome command line, a call that answered `is a Python-only tool`, compiling, testing, reading the console or taking a screenshot of Unity through the command line
> **References**: `.unikit/memory/code/stack/references/unity-biome-mcp-connection-session.md` (connection, tool visibility, reply rewriting, error vocabulary), `.unikit/memory/code/stack/references/unity-biome-mcp-batch-transactions.md` (batch grammar, atomic edits, undo), `.unikit/memory/code/stack/references/unity-biome-mcp-scene-objects.md` (scenes, objects, components, property and value syntax, events), `.unikit/memory/code/stack/references/unity-biome-mcp-prefabs-assets.md` (prefabs, asset database, ScriptableObjects, project settings), `.unikit/memory/code/stack/references/unity-biome-mcp-csharp-compile.md` (sync and compile loop, execute_code), `.unikit/memory/code/stack/references/unity-biome-mcp-tests.md` (NUnit runs and their durable record), `.unikit/memory/code/stack/references/unity-biome-mcp-playtest-dsl.md` (playtest scenario language), `.unikit/memory/code/stack/references/unity-biome-mcp-runtime-playmode.md` (Play Mode probes), `.unikit/memory/code/stack/references/unity-biome-mcp-ugui.md` (Canvas UI), `.unikit/memory/code/stack/references/unity-biome-mcp-uitoolkit.md` (UXML and USS), `.unikit/memory/code/stack/references/unity-biome-mcp-diagnostics-performance.md` (console, health checks, profiling), `.unikit/memory/code/stack/references/unity-biome-mcp-screenshots-visual.md` (captures and visual diff), `.unikit/memory/code/stack/references/unity-biome-mcp-animation.md` (clips, Animator, Timeline), `.unikit/memory/code/stack/references/unity-biome-mcp-materials-vfx.md` (materials, shaders, particles), `.unikit/memory/code/stack/references/unity-biome-mcp-physics-spatial.md` (colliders, spatial queries, NavMesh)

> Notation: inside tables a literal pipe is written `\|` because of Markdown escaping. The real character is a bare `|`.

---

## Core Model

- `ubiome` and `unity-biome-mcp` are one program of the package: started without a subcommand it is the MCP server
  over stdio; with `list`, `describe`, `call`, `batch`, `port`, `doctor` or `version` it is the command line. This
  rule is about the command line.
- A call sends one command **straight to the plugin** in the Editor over TCP and exits. The Python server is not on
  this path: no read cache, no distiller, no hint lines, no Play Mode or read-only guards of the server, no composite
  tools. An answer is the plugin's own text.
- `list` and `describe` read the MCP catalog of the same version (160 tools) inside the process, without an Editor.
  48 of those tools are not in the plugin (next section).
- The outcome is in the text. Exit `2`: the tool is not in the catalog (`error: tool '<name>' not found` on stderr,
  with `Did you mean:` when a close name exists). Exit `3`: a required argument is missing (an `example:` line on
  stderr) or an argument is not `key=value`. Exit `0`: everything else — an error of the Editor, a failed test run, a
  failed scenario, an empty answer and no Editor at all.
- The catalog carries no read-only annotation: every tool is listed as `effect: write`, so `list --effect read`
  selects nothing. Judge mutability from the description and the domain page.
- This rule is written against the command line and the plugin **v3.0.3**. The live catalog outranks it; compare
  `plugin_version:` of `get_capabilities` with `ubiome version` when in doubt.

## Tools That Exist Only in the MCP Server

These answer `'<tool>' is a Python-only tool — use the MCP server (not direct TCP) to call it`, with exit `0`:

`animator_intent` · `apply_scene_change` · `apply_template` · `ask` · `auto_fix` · `await_compile` · `brief_build` ·
`budget_status` · `checkpoint_create` · `checkpoint_restore` · `configure_objects` · `console_mark` · `debug` ·
`discover_tools` · `do` · `doctor` · `get_console_since` · `get_metrics` · `lint_playtest_suite` ·
`list_connections` · `list_skills` · `list_templates` · `load_session` · `mcp_status` · `navmesh_query` ·
`permission_prompt` · `reconnect_unity` · `release_smoke` · `resolve_tool_schema` · `run_playtest_suite` ·
`run_tests_wait` · `save_session` · `save_skill` · `save_template` · `scene_change_plan` · `screenshot_compare` ·
`set_llm_config` · `set_properties` · `setup_objects` · `smart_build` · `snapshot` · `sync_unity` · `ui_intent` ·
`uitk_intent` · `use_skill` · `verify_after_change` · `vfx_intent` · `watch`

- Through the command line they do not exist. Take the next bridge in the order — the Unity Biome MCP bridge carries
  them — and do not retry here.
- Some have a replacement on this path: `resolve_tool_schema` → `ubiome describe <tool> --json`, `discover_tools` →
  `ubiome list`, and the procedures below for compiling without `sync_unity`, testing without `run_tests_wait` and
  reading the console without `console_mark`. `verify_after_change`, the scene transactions, `checkpoint_*` and
  `screenshot_compare` have none.
- The reverse holds too: a command the plugin has but the catalog does not list (`get_status`, `sync`, `ping`) is
  refused with exit `2` before it reaches the Editor.

## Addressing the Editor

- Each running Editor writes `~/.unity-biome-mcp/ports/<port>.port`: line 1 its process id, line 2 the project path,
  line 3 the project name. The plugin takes its port from `UNITY_MCP_PORT` in the Editor's environment, then
  `ProjectSettings/MCPSettings.json`, then `Library/MCP_Port.json`, then a free one from 9500; a busy port is replaced
  by a free one for the running session only, and the port file always names the port in use.
- The command line picks `--port N` → `UNITY_MCP_PORT` → the first live port file **by file name**. It never compares
  the project: with two Editors open, a call without `--port` reaches the one that sorts first, from any folder.
- So every call carries `--port N`, and `N` comes from the port files. Take the file whose second line, compared
  without case and slash kind, is the root of this project (the nearest folder at or above the working directory that
  holds `ProjectSettings/ProjectVersion.txt`). Several such files — an Editor that moved to another port keeps its old
  file, with a live process id and a dead port — the newest by modification time, and when it refuses, the next. None:
  the Editor of this project is not running.
- Read the port files again before each group of calls and after a refused connection. Never take `N` from
  `ProjectSettings/MCPSettings.json`, `Library/MCP_Port.json` or the `env` of an MCP entry — they hold intentions —
  nor from `ubiome port` or `ubiome doctor`: after a port change the first named the dead port and the second counted
  the dead file as live.
- Every domain reload restarts the plugin's server, and the server resolves its port again in the order above: a
  reload after a compile took the intended port back once it was free, and left the file of the port it gave up. For a
  few seconds of a reload every port file of the project refuses; read them again after a few seconds — that is not a
  closed Editor.
- `--port N` reaches whatever Editor holds `N`; the answer does not name the project. The fresh read of the port file
  is the only guard, and the window between that read and the call stays open. The record of a test run is the one
  exception: its `project_identity` is the root of the project that ran it.
- A refused connection answers with the operating system's own text, localised (`[WinError 1225] …`), exit `0`.

## Calling

| Want | Write |
|---|---|
| Call a tool | `ubiome call <tool> key=value … --port N` |
| A value with a space | One quoted word: `"path=//Main Camera"` |
| Several steps | `ubiome call batch "commands=<one command per line>" on_error=continue --port N` |
| The schema of a tool | `ubiome describe <tool> --json --port N` — no Editor needed |
| The whole catalog | `ubiome list --json --port N` — no Editor needed |
| Find a tool | `ubiome list --flat --grep <word> --port N` |
| Plugin version and capabilities | `ubiome call get_capabilities --port N` → `unity:`, `plugin_version:`, `protocol:` |
| Editor state | `ubiome call editor action=state --port N` → `playing`, `compiling`, `scene`, `dirty`, `world_ready` |
| Command-line version | `ubiome version` |

- Keep `--port N` last: the shell permission of a call is `ubiome call *`, and the command has to begin with those
  words.
- The `batch` **subcommand** (`ubiome batch`, `--stdin`) answers its first line and then
  `'NoneType' object has no attribute 'send'` for each of the rest. Use the `batch` **tool** through `call`: it answers
  `[n] ok:` / `[n] err:` per line and a total `ok:N err:M`.
- `plugin_version` must equal `ubiome version`. When they differ, install the command line again at the version of the
  package: `uv tool install --force "git+https://github.com/german-krasnikov/unity-biome-mcp.git@v<version>#subdirectory=server"`.

### Paths per Shell

| Shell | A `path=` argument | Inside `script=` or `commands=` text |
|---|---|---|
| Git Bash | `path=//Root/Child` — one leading slash is rewritten into `C:/Program Files/Git/Root/Child` before the call | `/Root/Child` — two slashes answer `Object not found: //…` |
| PowerShell | `path=/Root/Child` — two slashes answer `STATE: '//…' not found` | `/Root/Child` |

A `MSYS_NO_PATHCONV=1` prefix also stops the rewrite, but the command then no longer begins with `ubiome` and falls
outside its permission.

## Procedures on This Path

| Task | Calls | Accept only |
|---|---|---|
| Compile | `call recompile` → `call editor action=state` until `compiling:False` → `call get_compile_errors` | `No compilation errors`, or `N compilation error(s):` with `<file>:<line>:<col>: … error CS…` per error |
| NUnit tests | `call run_tests mode=EditMode <selector> request_id=<own key>` → `call get_test_run run_id=<id> --follow 5s` | In the `text` field of the NDJSON line (a JSON string): `state: terminal`, `outcome: passed`, `expected_count > 0`, zero `failed`, `build_coherent: true`, `project_identity` the root of this project |
| Console | note the time → the change → `call get_console count=<n> level=Error,Exception,Assert` | Entries newer than the noted time, with this path's own lines set apart (below) |
| Scenario in Edit Mode | `call run_playtest "script=# @needs editmode<newline>ASSERT /Path\|Component\|member == value"` | `PLAYTEST: 1/1 … OK`; a fail is `PLAYTEST: 0/1` plus a `FAIL` line, also exit `0` |
| Scenario in Play Mode | `call editor action=play` → `call editor action=state` until `playing:True` and `world_ready:True` → `call run_playtest "script=…"` → `call editor action=stop` | As above |
| References | `call validate_references path=//Root depth=2` | No `[MISSING]` and no `ERROR`; `0 ERROR, 0 OK` on a root without reference fields proves nothing |
| Screenshot | `call screenshot width=W height=H` | The answer is empty: the frame is the newest `<project>/ScreenShots/<date>_<time>_screenshot_<guid>.png`, of size W×H |

- `recompile` is `AssetDatabase.Refresh()` with an immediate `ok`. Nothing on this path checks that the compiled
  assemblies match the sources — `sync_unity` is MCP-only; the `build_coherent` field of a test run is the nearest
  signal. Close a claim that needs the freshness check through the MCP bridge.
- Selectors of `run_tests`: `assemblies=`, `categories=`, `tests=` (comma-separated lists), `group=`, or `filter=` (its
  regex rules are in `unity-biome-mcp-tests.md`). The dispatch answers `tests-started|request_id=…|run_id=…` before
  the run ends. After a lost answer read the record by `run_id`; never dispatch again with a new key.
- A test run is refused while a loaded scene is dirty, as on the MCP path. What happens to a dirty scene is the user's
  answer; never save or discard it to get the run through.
- There is no console marker here. No console read reports an overflow: after 30 000 messages every read returned 450
  entries without a warning. An answer of exactly that size after a large operation means entries were evicted;
  repeat the operation with a narrower scope.
- After `editor action=play` the domain reloads: wait with `editor action=state` before the first scenario step, and
  read the port files again if a call is refused.

## Console Lines of This Path

Every call writes into the Editor console a pair `🧬 unity-biome-mcp-cli connected from 127.0.0.1:…` /
`… disconnected (gen=N)`, and every failed call an `[Error] 🧬 Command failed: …` line. They are the agent's own, not a
regression of the project: set them apart before any console claim.

## Cost

About 1.4 s per call once installed with `uv tool install` (the first, cold call about 3.7 s); 7–15 s through `uvx`.
Group compatible steps into one `call batch`. Install with `uv tool install`, and never route a skill through `uvx`: a
permission for `uvx` lets any package run.

## Domain Lookup Workflow

The domain pages are the ones of the Unity Biome MCP rule. Open the page for the work at hand before the first call in
that domain; a tool it names that answers `is a Python-only tool` here is not on this path.

| The task involves… | Open |
|---|---|
| An odd reply or error text, port files | `unity-biome-mcp-connection-session.md` (its error vocabulary holds here; its server layer does not) |
| Combining commands, undo | `unity-biome-mcp-batch-transactions.md` |
| Scenes, hierarchy, GameObjects, components, serialized properties, references, events | `unity-biome-mcp-scene-objects.md` |
| Prefabs, assets, ScriptableObjects, project settings, packages, builds | `unity-biome-mcp-prefabs-assets.md` |
| C# files, compile errors, `execute_code` | `unity-biome-mcp-csharp-compile.md` |
| NUnit runs and their record | `unity-biome-mcp-tests.md` |
| `.playtest` scenarios | `unity-biome-mcp-playtest-dsl.md` |
| Play Mode probes | `unity-biome-mcp-runtime-playmode.md` |
| Canvas, `RectTransform`, uGUI controls | `unity-biome-mcp-ugui.md` |
| UXML, USS, `UIDocument` | `unity-biome-mcp-uitoolkit.md` |
| Console, scene and reference health, performance | `unity-biome-mcp-diagnostics-performance.md` |
| Screenshots | `unity-biome-mcp-screenshots-visual.md` |
| Animation clips, Animator, Timeline | `unity-biome-mcp-animation.md` |
| Materials, shaders, particles | `unity-biome-mcp-materials-vfx.md` |
| Colliders, raycasts, NavMesh | `unity-biome-mcp-physics-spatial.md` |

## Anti-patterns

- **A call without `--port`.** With two Editors open it reaches the wrong one, silently.
- **Exit `0` read as success.** The outcome is in the text, always.
- **Retrying an MCP-only tool here.** `is a Python-only tool` is final for this path.
- **The `batch` subcommand.** Use the `batch` tool through `call`.
- **A port from the settings, `ubiome port` or `ubiome doctor`.** Only the port file that names this project.
- **A refused connection right after a compile read as a closed Editor.** The domain is reloading; read the port files
  again.
- **A `MSYS_NO_PATHCONV=1` prefix.** It breaks the permission; write `path=//…` in Git Bash.
- **`uvx` in a skill or a permission.**
- **A compile verdict from `recompile`.** It answers before anything compiled.

## Source Map

| Source | Used for |
|---|---|
| `german-krasnikov/unity-biome-mcp` v3.0.3: `server/pyproject.toml`, `server/src/unity_mcp/cli.py`, `CHANGELOG.md` (3.0.1, 3.0.3) | Entry points, the direct TCP path, port extraction |
| `german-krasnikov/biome-mcp@140bf18`: `src/biome_mcp/cli/{app,handlers,resolver,ports,provider}.py` | Exit codes, port resolution, the catalog in the process |
| Plugin `com.unity-biome-mcp.editor` 3.0.3: `CommandRouter.cs`, `CommandRouter.Registration.cs`, `ClientConnectionHandler.cs`, `PortFileManager.cs`, `Transport/PortResolver.cs`, `CommandRegistry.Register*` | `get_capabilities`, `recompile`, console lines, port choice on every domain reload, the 48 tools without a plugin command |
| Live measurements on v3.0.3, Unity 6000.3, two Editors, Git Bash and PowerShell (2026-11-29, 2026-11-30) | Every procedure, exit code and path form above |

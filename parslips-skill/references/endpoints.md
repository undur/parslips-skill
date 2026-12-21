# Parslips — Driving the Editor from an Agent or External Tool

The Parslips Eclipse plugin (the editor for the Parsley template language) exposes HTTP
hooks so an external tool — a script, or an AI agent editing files outside Eclipse — can
close the edit→see-it-run loop without a human relaying anything by hand.

This is the reference: endpoints, parameters, response shapes, runtime differences and
setup. The doctrine — what to do when, and the traps — is in `SKILL.md`; it isn't
repeated here.

## Contents
- Runtimes — what differs between ng-objects and WebObjects
- Dev server — the endpoint table, then one section per endpoint group:
  `/launch` `/stop` `/restart` · `/createProject` `/importProject` · `/apps` ·
  `/refreshProject` · `/validate` · `/elementApi` `/elementRegistry` · `/context`
  `/componentApi` `/keypath` `/find` `/callers` · `/rename` `/quickfix` · `/console` · `/status` `/problems` ·
  `/revalidate` `/purgeMarkers` · `/threads` · `/dialogs` · `/breakpoints` · `/activity` `/watch`
- Log endpoint, Eval endpoint, Runtime-problems endpoint — the app-side endpoints
- Template conventions
- Setup (for the developer)

## Runtimes

The hooks work the same for both runtimes; two things differ:

- **Project type** — `project.base=ng` or `project.base=wo` in `build.properties`
  (selects component types, validation root, template format; absent → probed).
- **App-runtime endpoint URLs** — `log`, `eval` and `problems` live in the app runtime,
  not the plugin. On WebObjects/Wonder (wonder-slim's ERExtensions) the form is
  `…/<App>.woa/<endpoint>`; on ng-objects it's `…/ng/dev/<endpoint>`. Same parameters and JSON on
  both. `/apps` and `/status` report each app's `runtime` (`ng`/`wo`), so build the form
  from that rather than guessing.

## Dev server

`http://localhost:9485` — **loopback only**, no auth (loopback *is* the trust boundary).
Plain `GET`; responses are JSON, except `/console` (plain text), `/watch` (HTML) and a few
fire-and-forget endpoints that answer `ok`. Port is configurable in Eclipse prefs.

Every refusal has one of two shapes (the rule for reading them is in `SKILL.md`):
`{"error":"missing required parameter 'component'"}` when the call itself is wrong, or the
endpoint's usual shape with its outcome empty plus `reason` (and often `hint`, the call
that fixes it) when the call was fine but nothing happened:
`{"projects":0,"components":0,"reason":"project 'X' is closed","hint":"/openProject?project=X"}`.
Both answer HTTP 200; 500 is a dev-server bug, answered `{"error":"internal error: …","internal":true}`.

| Endpoint | Params | Does |
|---|---|---|
| `/` (or `/help`) | | Self-describing JSON index of every endpoint. Unknown paths answer with it too. |
| `/where` | `path` | Whether a directory is in an Eclipse workspace project: `inWorkspace`, `project`, `projectPath`, `relative`; or a `reason`. For a git worktree of a checkout Eclipse has, `workIn` names the directory to edit instead. Call it with your working directory before the first edit. |
| `/status` | `app?` | One entry **per launch config** (of the named project, or all): running/mode/uptime, `lastTouchedSeconds` (how long ago it was last worked on through the dev server; `null`: not recently — a recently touched app is in use), `projectOpen`, `compileErrors`, `registered` port/pid/runtime + `reachable` (a TCP probe). Plus `dialogs`: open modal dialogs, and per app `suspendedThreads` when the debugger stopped any (see `/threads`). A name nothing matches comes with a `reason`. |
| `/refreshProject` | `project?`, `build?`, `clean?` | Refresh project(s) from disk + incremental build. `ok` on a clean build, a JSON `buildErrors` report otherwise; `refreshed:false` + `reason` for an unknown or closed project (the closed case's `hint` is the `/openProject` call). Only `ok` means it worked. Also rescans the project's git repository, as `/refreshGit` does. |
| `/refreshGit` | `project?` (comma-separated) | After git ran outside Eclipse (commit, push, pull, checkout, rebase): rescan the repositories the projects are in (every open project's without `project`), so Eclipse's git badges show the current state. `{"rescanned":[{"project","repository"}],"notInGit":[…]}`; a `reason` for an unknown or closed project, or when EGit isn't installed. |
| `/problems` | `project?`, `severity?`, `limit?` | Problem markers as JSON, grouped `projects[]` (each with `count`, `shown`, `problems[]`); a named project that yields nothing comes with a `reason` (clean, closed, or unknown). |
| `/validate` | `component`, `project?` | Validate a component's template; problems as JSON. `found:false` carries a `reason`. |
| `/revalidate` | `project?` | Revalidate EVERY template in a project (or the workspace). Slow: generous timeout. An unknown or closed project is a `reason` (closed: `hint` opens it). |
| `/purgeMarkers` | `project?` | Delete orphaned untyped problem markers on js/css/html/xml (legacy-validator leftovers). Typed markers untouched. An unknown or closed project is a `reason`. |
| `/elementApi` | `element` (name or comma-list), `project?`, `runtime?`, `raw?` | An element's resolved binding API as JSON. `raw=true` returns the `.apiext` XML. |
| `/elementRegistry` | `project`, `filter?` | Every element the project can use: name, class, `tags` (shortcuts/aliases), `origin`, `definition`, `deprecated`, `overriddenBy`. |
| `/context` | `component`, `project?` | Everything before editing a component, in one call: files, class, API, current problems, the elements its template uses (with their bindings), and its callers. |
| `/componentApi` | `component`, `project?` | What one of the project's own components accepts: its `.apiext`/`.api`, else its settable keys with types and declarations. |
| `/keypath` | `component`, `keypath`, `project?` | Resolve a keypath hop by hop: each segment's type and declaration; for a broken one, the failing key, the type it was looked up on, and suggestions. |
| `/find` | `component`\|`class`, `key`, `project?` | A key's declaration, its uses in templates, and its Java references. `class=` (a model class): every template keypath segment, in any component, that resolves to the key. |
| `/callers` | `component`, `project?` | Every template that uses the component (`<wo:Name>`, `X : Name {}`), in its project and the projects depending on it. |
| `/rename` | `kind=component\|key\|element`, `component` (or `class` for a key), `to`, `from` (key/element), `preview?` | Rename across Java, HTML and WOD atomically through the editor's refactorings; `preview=true` lists the changes only. Undoable from Eclipse's Edit menu. |
| `/quickfix` | `component`, `problem?`, `fix?`, `type?` | List a component's template problems with the editor's fixes; `problem=ID&fix=ID` applies one and answers with what's left. |
| `/launch` | `config?`/`app?`, `mode?`, `open?`, `ignoreErrors?`, `allowMultiple?`, `waitForPort?`, `timeout?`, `port?`, `args?`, `stopOthers?` | List configs, or start one with preflight and wait-until-ready. A held target port is left to its holder (it may be in use): the launch runs on the next free port (`movedFrom`, `port`), with `holders` and each one's `lastTouchedSeconds`. `stopOthers=true` stops the holders (hard-killed if they won't stop) and takes the port: ask the developer first. `port=N` picks the port. Never raises Eclipse's launch dialogs. With `waitForPort`, `ready:true` means the port answered and the process was still alive 1.5s later (an app failing in its `Application` constructor opens its port first, then dies: that's `ready:false`). A dead process or a stall (no port and no output for 15s) answers `ready:false` at once, with `lastOutput`. |
| `/stop` | `app`/`config`, `force?` | Stop a running app (terminate, or `force=true` to hard-kill the registered pid). |
| `/restart` | `app`/`config`, `refresh?` (+ `/launch` params) | refresh+rebuild named projects → stop → wait for termination → launch. Per-stage results. With compile errors it refuses (`restarted:false`) before stopping, leaving the app up. |
| `/console` | `app`/`config`, `tail?` | The launch's console output (default last 100 lines), kept after the process dies. Header: state, exit code, end time, and a port-clash note when a sibling launch started just before this one ended. Nothing launched under that name: `captured:false` + `reason`. |
| `/threads` | `resume?` | Threads the debugger suspended (breakpoint, exception, compile error, uncaught exception) per app, with `reason` and `at` (class, method, line); `resume=all` (or an app name) resumes. `autoResumed` lists recent suspensions resumed automatically in dev-server launches. |
| `/dialogs` | `press?`, `close?`, `title?` | List Eclipse's open modal dialogs; `press=BUTTON` presses one; `close=true` closes the topmost; `title=TEXT` targets one. |
| `/breakpoints` | `skipAll?` | List workspace breakpoints; `skipAll=true/false` toggles Skip All Breakpoints (any other value is an `error`). |
| `/createProject` | `name`, `template`, `package?`, `location?`, `launch?` (+ `/launch` params) | Generate a project from a bundled template (`ng-objects-app`, `wonder-slim-app`, `maven`), import it through m2e, make an application launchable, optionally launch it. |
| `/importProject` | `path` | Import an existing Maven project directory into the workspace through m2e; an application gets a launch configuration if it has none. |
| `/openProject` | `project`, `related?` | Open a closed project **plus its workspace dependencies** (transitive, pom-resolved), then clean-build. `related=false` for just the one. No open-everything option, by design. An unknown project is `opened:[]` + `reason`. |
| `/apps` | `name?` | Running apps: port, `runtime`, pid, and the dependencies whose source is open in the workspace. `name` → one app. |
| `/activity` | `since?`, `clear?` | The dev server's request feed: every handled request with query, status, duration and (capped) response. `since=SEQ` is the poll cursor. |
| `/watch` | | A live spectator page (HTML) over `/activity`: narrated requests with a running tally. For the human's screen. |
| `/refresh` | `path` | Refresh one resource: an absolute file-system path (a file just created on disk included) or a workspace path. `refreshed:false` + `reason` when it's in no open project. |
| `/openComponent` | `component`, `app?`, `lineNumber?`, `offset?`, `length?` | Open a component in the editor, revealing a line or a character range (`offset`/`length` as `/validate` reports them). `opened:false` + `reason` when no open project has it. |
| `/openJavaFile` | `className`, `lineNumber?`, `app?` | Open a Java file (fully qualified `className`), at a line if given. `opened:false` + `reason` when no open project has it. |
| `/registerApp` | `name`, `port`, `pid?`, `runtime?` | (App-side, automatic) An app announces itself at startup. You won't call this. |

Older plugin builds expose a subset — the index at `/` lists exactly what a build offers;
a plain `ok` from `/` means only the classic endpoints (`/refreshProject`, `/validate`,
`/launch`, `/stop`, `/apps`) exist.

### `/launch`, `/stop`, `/restart`

```bash
curl -s 'http://localhost:9485/launch'                                        # list configs: {"configs":[{"name":…,"project":…}]}
curl -s 'http://localhost:9485/launch?config=MyApp%20-%20Local'               # by exact config name
curl -s 'http://localhost:9485/launch?app=MyApp&waitForPort=1200&timeout=30'  # by project name; block until ready/dead/stalled
curl -s 'http://localhost:9485/launch?app=MyApp&mode=run'                     # run mode (default is debug)
curl -s 'http://localhost:9485/restart?app=MyApp&refresh=my-model&waitForPort=1200'
curl -s 'http://localhost:9485/stop?app=MyApp'                                # clean terminate
curl -s 'http://localhost:9485/stop?app=MyApp&force=true'                     # kill -9 the registered pid
```

**Resolution.** An exact config name wins; otherwise the query is a project name, and when
the project has several Java-application configs the one whose name contains `local`/`dev`
is preferred. If it still can't choose safely it launches nothing and returns
`{"launched":false,"reason":"ambiguous…","candidates":[…]}`. Only Java-application configs
count (Maven, JUnit etc. are ignored).

**Preflight** — each refusal names the reason and the override:

- project **closed** → `open=true` opens it and its workspace dependencies (transitively,
  pom-resolved — Maven workspace resolution only sees open projects), clean-builds, then
  launches; the response lists `opened`.
- **compile errors** in the project *or any project it depends on* (checked after the
  same incremental pre-launch build Eclipse does) → `errorProjects[]` with the first
  problems of each, and a `hint` naming the clean-rebuild call per project;
  `ignoreErrors=true` overrides.
- config **already running** → use `/restart`, `port=N` for a second instance alongside,
  or `allowMultiple=true`.
- **port held** — the target port is the config's `-WOPort` (default 1200). Not a refusal,
  and the holder is left alone: it may be in use. The app launches on the next free port,
  `"port":1201,"movedFrom":1200,"portNote":"…"`, and `waitForPort` follows it there.
  `"holders":[{"name":"X","lastTouchedSeconds":40}]` names each app on the port and how long
  ago it was last worked on through the dev server (refresh, validate, launch, rename…
  naming its project; `null`: not recently). `stopOthers=true`, once the developer has said
  so, takes the port: it stops the holders it can name (registered apps and Eclipse
  launches), waits up to 5s, hard-kills holders with a registered pid that didn't let go,
  waits 3s more, and launches; the response lists `stopped`. `port=N` launches on N: a
  `-WOPort N` program argument is injected into an **unsaved working copy** of the
  configuration (the saved config is untouched), and `waitForPort` defaults to N. `args=…`
  appends further program arguments the same way.

Launches are made with Eclipse's own prompting disabled, so no launch dialog can appear;
launch failures come back as `launched:false` with Eclipse's message as the `reason`. Unsaved editor buffers are not saved (the launch
reflects what's on disk).

**`waitForPort=N`** delays the response until the port answers (`"ready":true` with
`startupMillis`), the launched process terminates (`"ready":false`, `reason`, `lastOutput`,
pointer at `/console`), the app stalls, with no port and no output for 15s
(`"reason":"stalled: …"`, `lastOutput`, `suspendedThreads`, `threads`, a `hint`), a modal
dialog appears after the launch (`"reason":"blocked by a modal dialog"` with the dialog),
or `timeout` seconds (default 60) pass. A process that has ended counts as terminated even
while Eclipse's debug target for it lingers. That case used to read as "still starting"
until the timeout. Don't know the port yet?
Launch without it, poll `/status?app=NAME` until the running config's `registered.port`
appears, then use `waitForPort` from then on. Mode defaults to **debug** (hot-code-replace
needs it).

`/restart` composes stop → wait for actual termination → refresh+rebuild the projects in
`refresh=` → launch, reporting each stage (`stop`, `refresh[]` — one object per project,
`{"project","refreshed":true,"buildErrors":0}` or the refresher's build report — and
`launch`); all `/launch` parameters pass through.

### `/createProject` and `/importProject`

```bash
curl -s --max-time 300 'http://localhost:9485/createProject?name=my-app&template=ng-objects-app&location=~/git&launch=true&waitForPort=1200'
curl -s --max-time 300 'http://localhost:9485/createProject?name=my-logic&template=maven&package=is.example.logic'
curl -s --max-time 300 'http://localhost:9485/importProject?path=~/git/some-existing-project'
```

```json
{ "created":true, "project":"my-app", "template":"ng-objects-app", "path":"/Users/you/git/my-app",
  "package":"my.app", "entryFile":"src/main/resources/ng/app/components/Main.html",
  "compileErrors":0, "mainClass":"my.app.Application", "launchConfig":"my-app",
  "launch":{ "launched":true, "ready":true, "readyPort":1200, … } }
```

- `template`: `ng-objects-app` (standalone templates, `project.base=ng`), `wonder-slim-app`
  (bundle templates, `project.base=wo`), or `maven` (a plain jar project — pom, `src/main/java`,
  `src/test/java`, JUnit — for supporting logic; no launch config). `ng`/`wo` are accepted.
- `package` defaults to one derived from the name (`my-cool-app` → `my.cool.app`); it is also
  the Maven groupId. `location` is the **parent** directory (`~` is expanded; default: the
  Eclipse workspace directory).
- The call returns once m2e has imported the project and the first build has settled, so
  `compileErrors` (with `problems` when non-zero) is trustworthy. First use of a template can
  take a while: Maven downloads the framework's dependencies. Use a generous timeout.
- Refusals are `{"created":false,"reason":…}`: invalid name or package, a workspace project
  of that name, a non-empty target directory (use `/importProject`), a missing parent.
- Without `launch=true` the response carries a `hint` with the `/launch` call. With it, every
  `/launch` parameter passes through and the launch result is embedded as `launch`.
- `/importProject` answers `{"imported":true,"project":…,"compileErrors":N}` plus
  `mainClass`/`launchConfig` for an application (`principalClass` in `build.properties`);
  a directory already in the workspace is reported (`imported:false`, with the project name
  and whether it's closed) rather than imported twice. Only Maven projects (a `pom.xml`).

### `/apps` — port, runtime, and readable dependencies

```bash
curl -s 'http://localhost:9485/apps'                 # {"apps":[…]}
curl -s 'http://localhost:9485/apps?name=MyApp'      # {"found":true,"app":{…}} or {"found":false,…}
```

```json
{ "name":"MyApp","port":1200,"running":true,"runtime":"ng","lastSeen":1780611151951,"pid":"24067",
  "dependencies":[ {"name":"ERExtensions","path":"/Users/you/git/wonder-slim/ERExtensions",
                    "sourceFolders":["/Users/you/git/wonder-slim/ERExtensions/src/main/java"]} ] }
```

- `runtime` (`ng`/`wo`) selects the runtime endpoint form: `ng` → `…:<port>/ng/dev/<endpoint>`,
  `wo` → `…:<port>/cgi-bin/WebObjects/<App>.woa/<endpoint>` (`<App>` is the app's `name`;
  `<endpoint>` is `log`, `eval` or `problems`).
- `running` is a live TCP probe of the port, made when you call; dead entries are dropped
  (apps don't deregister). It says the port answers, not that the app is healthy.
- `dependencies` — the app's dependencies whose **source is open in the workspace**: the
  libraries you can read and fix. Jar-only dependencies are omitted. Computed live.

### `/refreshProject`

```bash
curl -s 'http://localhost:9485/refreshProject?project=MyApp'   # omit project → all open projects
```

`build` defaults true; `clean` defaults false and must stay false while the app runs (a
clean+full build yields no per-class delta for the swapper). Blocks until the build
settles. Returns `ok`, or a JSON report:

```json
{ "refreshed":true, "buildErrors":2,
  "projects":[ {"project":"MyApp","problems":[ {"resource":"src/main/java/…","line":42,"source":"java","message":"…"} ]} ],
  "hint":"the build settled but did NOT compile cleanly — the running app is still on the previous classes" }
```

### `/validate`

```bash
curl -s 'http://localhost:9485/validate?component=SearchPage&project=MyApp'
```

```json
{ "component":"SearchPage", "found":true,
  "files":["/MyApp/…/SearchPage.html"],
  "problems":[ {"severity":"error","line":17,"charStart":420,"charEnd":448,
                "message":"…","file":"/MyApp/…/SearchPage.html"} ] }
```

- Refreshes the component's files from disk first, so it sees your edit without a prior
  `/refreshProject` — but it does not make the edit take effect in the app.
- `project` narrows the search to that project; without it (or if the hint fails) every
  open project is searched.
- `"found":false` comes with a `reason`: the hinted project is **closed** (open it with
  `/openProject`; `/status` shows `projectOpen`), the hinted project **doesn't exist**, or
  **no open project has the component**.
- `severity` error/warning/info; `line` 1-based; `charStart`/`charEnd` pair with
  `/openComponent`'s `offset`/`length`. Works for `.wo` bundles and standalone `.html`.
- A warning that a component "synchronizes its bindings: if it changes 'x', pushing it back
  … fails" matters only if that component assigns `x`. Check its source: if it only reads it,
  leave the binding, or end it with `// VALID` (`name="$person.fullName // VALID"`) to silence
  the warning; if it assigns it, bind a settable key. Never add `// VALID` without checking.

### `/elementApi`

```bash
curl -s 'http://localhost:9485/elementApi?element=WOPopUpButton&project=MyApp'
curl -s 'http://localhost:9485/elementApi?element=str,WOTextField&project=MyApp'   # comma-list; aliases resolve
curl -s 'http://localhost:9485/elementApi?element=WOString&raw=true'               # the .apiext XML instead
```

```json
{ "elements":[
  { "requested":"str", "resolved":"WOString", "kind":"apiext",
    "api":{ "name":"WOString", "content":"forbidden", "unknownAttributes":"forbidden",
            "bindings":[ {"name":"value","required":true,"direction":"pull",
                          "pull":[{"type":"java.lang.Object"}],"push":[], "doc":"…"} ],
            "constraints":[ {"kind":"choose","max":1,"message":"at most one of 'formatter', 'dateformat' or 'numberformat' may be bound","alternatives":[…]} ] } } ] }
```

- Names resolve as a template resolves them: the project's tag aliases
  (`parsley-tag-aliases.properties` in WO projects, `ng-tag-aliases.properties` in ng projects; recursive) and the classic shortcuts. `resolved` is
  what the name became; `kind` is `apiext` (rich), `api` (legacy) or `none` (no definition,
  `api` null).
- Per binding: `pull`/`push` arrays of `{type, interpretation?}`; `direction` is
  `pull`/`push`/`both`/`none`; plus `required`, `default`, `defaults`, `deprecated`.
  Constraints carry the generated human `message`.
- A **hybrid project** (a WO app that also serves ng components) holds templates of both
  runtimes; a template under `ng/<namespace>/components/` is an ng template, the rest are WO.
  `/elementApi` answers for the project's own runtime unless you pass `runtime=ng` or
  `runtime=wo` — use the runtime of the template you're editing.
- `debug=true` (with `project`) adds a `lookup` block: the element class the name resolves to,
  the runtime's root class, and each search hit with whether it extends the root. Use it when a
  template says "the class for X is missing" but `/elementApi` resolves X fine.
- In ng-objects projects the definitions are ng-objects' own (`NGString`, `NGCheckbox`…),
  never the WebObjects element of the same name.

### `/elementRegistry`

```bash
curl -s 'http://localhost:9485/elementRegistry?project=MyApp&filter=update'
```

```json
{ "project":"MyApp", "count":9, "filter":"update", "elements":[
  { "name":"AjaxUpdateContainer", "class":"er.ajax.elements.AjaxUpdateContainer", "origin":"AjaxSlim", "definition":"apiext" },
  { "name":"WOConditional", "class":"…WOConditional", "origin":"JavaWebObjects-5.4.3", "definition":"apiext", "overriddenBy":"ERXWOConditional" } ] }
```

The project's whole roster: framework elements and the project's own components. `tags` are
the names that resolve to an element (`str`, `string` → `ERXWOString`); `overriddenBy` is
what a name is replaced with under the project's aliases; `definition` is `apiext`, `api` or
`none`. A big classpath takes a second or two.

### `/context`, `/componentApi`, `/keypath`, `/find`, `/callers` — a project's own code

These answer questions about the project's components the way the editor does, so you don't
reconstruct them by reading Java and grepping templates.

A component name is looked up in `project` first, then in every open project, and must be
unique there. When it isn't, the answer is a `reason` and not a guess: several projects have
it (pass `project=`), or two classes in one project share the simple name in different
packages, so the component's files can't be told apart (components are found by simple name;
the reason names both files).

```bash
curl -s 'http://localhost:9485/context?component=Shelf'               # before editing: the whole picture
curl -s 'http://localhost:9485/componentApi?component=Badge'          # what <wo:Badge …> takes
curl -s 'http://localhost:9485/keypath?component=Shelf&keypath=game.homeTeam.rating'
curl -s 'http://localhost:9485/find?component=Shelf&key=title'        # declaration + uses
curl -s 'http://localhost:9485/callers?component=Badge'               # who uses <wo:Badge>
```

`/context` is `/componentApi` plus `validation` (as `/validate` answers), `uses` and `usedBy`
(as `/callers` answers):

```json
{ "component":"Shelf", "found":true, "project":"MyApp", "class":"app.components.Shelf", "format":"bundle",
  "files":{ "html":"/MyApp/src/main/components/Shelf.wo/Shelf.html", "java":"/MyApp/src/main/java/app/components/Shelf.java" },
  "source":"keys",
  "bindings":[ { "name":"title", "type":"java.lang.String", "declaredIn":"app.components.Shelf", "via":"field",
                 "at":{ "file":"/MyApp/src/main/java/app/components/Shelf.java", "line":9 } } ],
  "validation":{ "component":"Shelf", "found":true, "files":[], "problems":[] },
  "uses":[ { "name":"Badge", "resolved":"app.components.Badge", "definition":"keys", "bindings":["label"] },
           { "name":"str", "resolved":"WOString", "definition":"apiext", "bindings":["value","escapeHTML","…"], "required":["value"] } ],
  "usedBy":{ "component":"Shelf", "count":0, "components":[], "callers":[] } }
```

- **`/componentApi`**: `source` is `apiext`/`api` (then `api` is the full API, as
  `/elementApi` renders it) or `keys`: the component declares nothing, so its bindings are its
  settable keys (setters and fields declared in the project, when it synchronizes) and the
  names it reads with `valueForBinding("x")` and kin (`via: valueForBinding`), each with `at`.
- **`/keypath`**: `segments` has one entry per resolved key (`key`, `type`, `declaredIn`,
  `via`, `at`; framework members have `at.binary` instead of a file). `valid:false` adds
  `invalidKey`, `on` (the type it was looked up on) and `suggestions`. A key reached through
  `Object`, a collection or a component can't be checked statically: `valid:true` with
  `unchecked` naming it. `settable` says whether a valid value can be pushed back (a form
  field's `value`). A leading `$` is fine.
- **`/find`**: `declaration` (`file`, `line`, `member`, `via`, `type`), `templates` (uses in
  the component's own HTML/WOD) and `java` (JDT references). Every location has `file`,
  `line`, `column` and `text`, the source line. One key at a time; for a keypath, `/keypath`.
  With `class=leaguedesk.model.Team` instead of `component=` it finds a model class's key:
  `declarations` (every member implementing it), and `templates` with every keypath segment
  in any component that resolves to it — by resolution, so `$team.name` counts and
  `$team.captain.name` (a Player's) doesn't. A simple class name works when it's unique;
  otherwise the refusal lists the candidates.
- **`/callers`**: `callers[]` locations with the calling `component`; `components` is the
  distinct list. Covers the component's project and every project that depends on it.

### `/rename` and `/quickfix` — changing code the editor's way

```bash
curl -s 'http://localhost:9485/rename?kind=key&component=Badge&from=caption&to=label&preview=true'
curl -s 'http://localhost:9485/rename?kind=key&component=Badge&from=caption&to=label'
curl -s 'http://localhost:9485/rename?kind=component&component=Badge&to=Tag'
curl -s 'http://localhost:9485/rename?kind=element&component=Badge&from=Caption&to=Text'   # a WOD element name
```

```json
{ "kind":"key", "component":"Badge", "from":"caption", "to":"label", "renamed":true,
  "changes":[ {"file":"/MyApp/src/main/java/app/components/Badge.java","edits":1},
              {"file":"/MyApp/src/main/components/Badge.wo/Badge.wod","edits":1},
              {"file":"/MyApp/src/main/components/Shelf.wo/Shelf.html","edits":1} ] }
```

- **`kind=key`** renames every member implementing the key, each in its own pattern (`caption()`
  → `label()`, `setCaption` → `setLabel`, `getCaption` → `getLabel`), their Java callers, the
  component's template uses, and the attribute at every call site (`<wo:Badge caption=…>` →
  `label=…`). A private field that isn't a key keeps its name.
- **`kind=component`** renames the class (every Java reference), its `.wo` folder or `.html`
  and files, and every `<wo:Name>`/`X : Name {}` in its project and dependent projects.
- A non-synchronizing component's bindings are the names it reads with `valueForBinding("x")`
  and kin: `kind=key` renames those literals too, and works for a binding that has no
  accessor at all.
- **`kind=key&class=pkg.Team`** renames a model class's key: its members (Java follows) and
  every template keypath segment reaching it, in the class's project and its dependents.
- Renaming a method under a running app: the app keeps calling it by its old name from
  lambdas and method references it already ran (`Comparator.comparingInt(Player::goals)`),
  so the next request can fail with `NoSuchMethodError`. The answer's `note` says so; the
  cure is `/restart`.
- **`kind=element`** renames `<webobject name="X">` and its `X : Type {}` in a bundle template.
- All conditions are checked before anything changes; a refusal (`reason`) touched nothing.
  `preview=true` returns `changes` without making them (a template can appear once per member
  renamed). Each rename is undoable from Eclipse's Edit menu. Java edits go through JDT, so
  references resolve exactly — never rename by hand across files.

```bash
curl -s 'http://localhost:9485/quickfix?component=Shelf'                          # problems + fixes
curl -s 'http://localhost:9485/quickfix?component=Shelf&problem=html:3:49&fix=1'  # apply one
```

```json
{ "component":"Shelf", "problems":[
  { "id":"html:3:49", "file":"/MyApp/…/Shelf.html", "line":3, "message":"There is no key 'titel' in Shelf. Did you mean 'title'?",
    "fixes":[ {"id":"1","fix":"replace","with":"title","description":"Replace 'titel' with 'title'"},
              {"id":"2","fix":"createKey","name":"titel","description":"Create key 'titel' in Shelf"} ] } ] }
```

- Fixes: `replace` (a suggestion), `createKey` (a private field with accessor and mutator;
  `type=` sets its type, default `java.lang.String`), `createAction` (an action method, for an
  action binding).
- Applying answers `fixed:true` with the component's `problems` after re-validation. A
  problem id is its position (`html:LINE:OFFSET`); after an edit, list again for fresh ids.
  A `replace` re-checks the text first and refuses if the template moved on.
- If the component's class is open in an editor with unsaved changes, a created key joins
  those unsaved changes (a `note` says so) rather than saving the developer's pending edits.

### `/console`

```bash
curl -s 'http://localhost:9485/console?app=MyApp&tail=200'
```

First line is a status header (`# config: MyApp - Local  state: terminated  exit: 1  ended: 19:44:21`);
when a launch of the same project started shortly before this one ended, a second header
line notes it (`# note: a launch of "MyApp - Dev" (same project) started 3s before this one
ended - …probably not a crash`). Then the raw console tail, stack traces included. One buffer per launch config, latest
launch wins, ~400k characters. The only source for startup failures and for an app that is
up but broken.

### `/status` and `/problems`

```bash
curl -s 'http://localhost:9485/status?app=MyApp'
curl -s 'http://localhost:9485/problems?project=MyApp&severity=warning&limit=50'
```

```json
{ "apps":[ {"config":"MyApp - Local","project":"MyApp","projectOpen":true,"compileErrors":0,
            "running":true,"mode":"debug","uptimeSeconds":2411,
            "registered":{"port":1200,"pid":"83933","runtime":"wo","reachable":true}},
           {"config":"MyApp - Production","project":"MyApp","projectOpen":true,"compileErrors":0,"running":false} ],
  "dialogs":[] }
```

`/status?app=NAME` matches every launch config of that project (or any config by exact
name), so read the entry with `running:true`. `compileErrors` counts Java errors only.
`reachable` is a TCP probe. `dialogs` lists open modal dialogs (`uiResponsive:false` is
added when the UI thread didn't answer within 3s).

```json
{ "projects":[ {"project":"MyApp","count":36,"shown":3,
                "problems":[ {"resource":"src/main/components/Main.wo/Main.html","line":2,"source":"parsley","message":"…"} ]} ] }
```

`/problems` is always grouped by project. `count` is the true total at the requested
severity; the list is capped by `limit` (its size in `shown`). When `project=` names a
project and `projects` comes back empty, a `reason` says whether it's clean, closed, or
not in the workspace — don't index `projects[0]` blindly. `source` is `parsley`
(template validation), `java` (JDT), `stock` (untyped legacy leftovers — purgeable) or
`other`. Errors only by default; `severity=warning` includes warnings.

### `/revalidate` and `/purgeMarkers`

```bash
curl -s --max-time 120 'http://localhost:9485/revalidate?project=MyApp'   # {"projects":1,"components":28,"canceled":false}
curl -s --max-time 600 'http://localhost:9485/revalidate'                 # whole workspace — tens of seconds
curl -s 'http://localhost:9485/purgeMarkers'                              # {"deleted":N,"files":M}
```

Template validation is per-file and event-driven, so a Java rebuild never refreshes
template markers. `/revalidate` recomputes them all; `/purgeMarkers` deletes markers of the
exact untyped problem type (never Parsley, JDT or WTP markers) on js/css/html/xml files.
Suspect phantoms → `/problems` (read the `source` mix) → `/revalidate` → `/purgeMarkers`.

### `/threads`

```bash
curl -s 'http://localhost:9485/threads'
curl -s 'http://localhost:9485/threads?resume=all'
```

```json
{ "suspended":[ { "app":"MyApp", "thread":"WorkerThread3", "reason":"breakpoint at line 42",
                  "at":{ "class":"app.components.Main", "method":"total", "line":42 } } ],
  "autoResumed":[ { "app":"MyApp", "reason":"compile error", "at":{…}, "time":1790937000000 } ],
  "hint":"/threads?resume=all - but a thread stopped on a compile error stops again: fix the error and refresh first" }
```

`reason` is `breakpoint at line N`, `exception TYPE` (an exception breakpoint someone set),
`compile error` or `uncaught exception` (Eclipse's "Suspend execution on…" debug
preferences). In apps the dev server launched, the last two are resumed at once, so the
request fails fast instead of hanging; they're listed in `autoResumed`. A refresh that
compiles with errors hot-swaps the broken classes into a running debug app all the same,
which is how a request can reach code that didn't compile.

### `/dialogs`

```bash
curl -s 'http://localhost:9485/dialogs'                     # {"uiResponsive":true,"dialogs":[{"title":…,"message":…,"buttons":["Proceed","Cancel"]}]}
curl -s 'http://localhost:9485/dialogs?press=Proceed'       # case-insensitive; & mnemonics and "..." ignored
curl -s 'http://localhost:9485/dialogs?close=true'          # the Escape / window-close path
curl -s 'http://localhost:9485/dialogs?press=OK&title=Hot'  # the dialog whose title contains "Hot"
```

### `/breakpoints`

`curl -s 'http://localhost:9485/breakpoints'` lists workspace breakpoints (resource, line,
enabled) and the Skip All Breakpoints state; `?skipAll=true` disarms all, `?skipAll=false`
re-arms.

### `/activity` and `/watch`

```bash
curl -s 'http://localhost:9485/activity'              # {"lastSeq":N,"entries":[{"seq","time","path","query","status","millis","response","responseLength","truncated"}]}
curl -s 'http://localhost:9485/activity?since=120'    # only entries after seq 120
curl -s 'http://localhost:9485/activity?clear=true'   # empty the buffer
```

The last 500 requests the dev server handled, responses capped at 16k characters
(`truncated` says so; `responseLength` is the full size). Requests to `/activity` and
`/watch` are never recorded. Useful when taking over from another session: what was
validated, launched, refreshed, and what came back. `/watch` is the same feed as a live
narrated page for the developer's screen.

## Log endpoint

From the app runtime, **dev mode only**. Port and form from `/apps`:

```
http://localhost:<PORT>/cgi-bin/WebObjects/<App>.woa/log    # WebObjects/Wonder
http://localhost:<PORT>/ng/dev/log                          # ng-objects
```

```bash
curl -s '.../log?tail=50'
curl -s '.../log?contains=MYDEBUG&tail=30'   # contains is case-sensitive
```

Buffer: the last ~2000 lines, captured after logging init (early boot output isn't there);
one entry per event, stack traces included. Dies with the app — `/console` doesn't.

## Eval endpoint

From the app runtime, **dev mode + loopback only**. Evaluates a Java snippet inside the
running JVM, against its live classes, statics and data. Same URL form as `log`, with
`eval` in place of `log`.

```bash
curl -s '.../eval?snippet=1%2B1'
curl -s --data 'MyModel.newContext().performQuery(q).size()' -H 'Content-Type: text/plain' '.../eval'
curl -s '.../eval?reset=true&snippet=…'      # discard the persistent session first
```

```json
{ "status":"ok", "value":"2", "diagnostics":[] }
{ "status":"error", "exception":"java.lang.NumberFormatException: …", "diagnostics":[] }
{ "status":"error", "value":null, "diagnostics":["cannot find symbol …"] }
```

- Snippet from the `snippet` param or the request body **as `text/plain`** — a
  form-encoded body (curl's `--data` default) is split on `=` and `&`, which mangles Java.
- The value is the snippet's last expression: end with it (`var n = q.size(); n`). A
  top-level `return x;` isn't an error but comes back with an empty `value`.
- The session persists (`var ctx = …` then use `ctx`); `reset=true` wipes it. Default
  imports: `java.util.*`, `java.util.stream.*`, `java.time.*`.
- `System.out`/`err` go to the app console — read them via the log endpoint.
- A non-terminating snippet hangs its request; a wedged eval needs an app restart.

**Render a page without a browser** (WebObjects) — to check what a template outputs:

```java
var page = com.webobjects.appserver.WOApplication.application().pageWithName("TeamList", er.extensions.appserver.ERXWOContext.newContext());
page.generateResponse().contentString().contains("expected text")
```

## Runtime-problems endpoint

From the app runtime, **dev mode only**: the binding-error boxes the app renders into
pages, as data. Same URL form as `log`, with `problems` in place of `log`.

```bash
curl -s '.../problems?tail=20'
curl -s '.../problems?contains=WORepetition'
curl -s '.../problems?clear=true'          # empty the buffer (mark a baseline)
```

```json
{ "problems":[ {"time":1783300000000,"kind":"Unknown key","element":"WOString","message":"…"} ], "count":1 }
```

Bounded to the last ~1000; a problem that renders every request is recorded every request.
The app-side complement to `/validate`: it catches the mistakes that only surface when a
request renders the tag.

## Template conventions

- **ng-objects** — usually **standalone**: one `.html` with inline bindings
  (`<wo:str value="$name" />`).
- **WebObjects/Wonder** — usually **bundle**: a `.wo` folder of `.html` + `.wod`
  (+ optional `.woo`), HTML using `<webobject name="X">` against named `.wod` entries.

## Setup (for the developer)

1. **Install the Parslips plugin** — Eclipse → *Help → Install New Software…*, add
   `https://undur.github.io/parslips/repository/`, pick the **Parslips** feature
   (listed as "Parsley Template Editor"), restart. Coexists with WOLips; set
   `project.base=wo` so Parslips wins on WO projects.
2. **Run the app from Eclipse in debug mode** (enables hot-code-replace).
3. **Recommended: enhanced reload** — run on **JBR** with
   `-XX:+AllowEnhancedClassRedefinition` + the **HotswapAgent** java agent; a
   `HOTSWAP AGENT: … reload` line confirms swaps. Without it, only method-body swaps.
4. **The app announces itself** — in dev mode the runtime registers its port and framework
   with the dev server at startup, so the agent discovers both through `/apps`; you don't
   have to tell it anything.
5. **Confirm:** `curl http://localhost:9485/` returns the endpoint index. Refused → plugin
   not loaded or wrong port (Eclipse prefs).
6. **Watch it work:** open `http://localhost:9485/watch` in a browser — a live, narrated
   feed of everything the agent asks the dev server to do.
7. **See what's running:** the **Running Apps** view (Parsley perspective, or *Window → Show
   View → Parsley → Running Apps*) lists every running app with its port, runtime, state and
   run/debug mode, who started it (you, or an agent through `/launch`/`/restart`) and when an
   agent last worked on it, with recently stopped apps below. From there the developer opens,
   restarts, stops or edits any of them, so an app an agent started may be stopped by hand:
   check `/status` before assuming it's still up.

# Design

How the bundle works, and why each non-obvious decision was made.

## The goal

Review a change **before** it becomes a pull request, without a commit and without a GitHub round
trip, and hand the findings back to whatever coding agent is editing the code.

## `preflight-code` - reviewing the working tree

PR-Agent's plain-diff mode only sees what you hand it as a diff. To review *uncommitted* work,
`preflight-code` builds a throwaway snapshot of the working tree:

1. a temporary `GIT_INDEX_FILE` is pointed at a scratch file;
2. `git read-tree HEAD` seeds it from `HEAD`;
3. `git add -A` stages the working tree (tracked edits **and** untracked files) into it;
4. `git write-tree` turns it into a tree. The `worktree` scope additionally wraps that tree in a synthetic
   commit (`git commit-tree`, authored as `preflight <preflight@localhost>`, with `commit.gpgsign=false` so
   a global `gpgsign = true` cannot break it); the `commit` scope needs no commit, because a tree is
   diffable directly;
5. that tree is diffed according to `PREFLIGHT_SCOPE` - against `HEAD` for the default `commit` scope, or
   against the base for the branch scopes.

The real index, `HEAD`, and history are never touched - the scratch index is deleted on exit.

`PREFLIGHT_SCOPE` chooses what step 5 diffs against:

| Scope | Diffs | Needs a base? |
|---|---|---|
| `commit` (**default**) | `HEAD` -> the snapshot (working tree + untracked; not `git diff HEAD`, which would miss untracked files) | no |
| `worktree` | the default branch -> the snapshot (the whole branch, plus uncommitted work) | yes |
| `head` | `base...HEAD`, committed content only (no snapshot: it builds no scratch tree) | yes |

`commit` is the default because it is the case the tool exists for: reviewing a change before it is
submitted. It does no fetch and resolves no base, so it works offline and cannot fail the way base
resolution can. Reviewing commit by commit also *covers* a multi-commit branch completely - the hook
checks each commit against the tree that was reviewed for it, so the union of the per-commit reviews
covers the branch, and content cannot reach it unreviewed.

`preflight-code` also fetches `origin` first, so it never diffs a stale base. The base is the first of these
that resolves to a commit: `PREFLIGHT_BASE` (the explicit override), `origin/HEAD`, the remote's own
`HEAD` (`git ls-remote --symref origin HEAD`, needed because a `--single-branch` clone and a hand-added
remote never create the local `origin/HEAD` symref), then `origin/main`, `origin/master`, `main`,
`master`. If none resolves it fails with exit 4 and names the candidates rather than guessing.

The verification order is the point, not the list. A base-resolution failure must be loud, because its
silent form is indistinguishable from an unreviewed tree: an unchecked fallback produces a fatal `git
diff` and an empty artifact dir, which the hook reports as "no review found" - a block on every later
commit, with nothing pointing at the base. Hence exit 4 naming the candidates rather than a guess.
[`history.md`](history.md) records the failure this replaced.

Finally it appends `.preflight/` to the repo's `.git/info/exclude` (per-clone metadata, shared by every
worktree, never committed).

## The streaming workaround (opt-in, per provider)

Some endpoints return a **wrapped** non-streaming envelope (a `{"data": ..., "success": true}` body, say)
that LiteLLM cannot normalize, while their streaming reply is standard SSE that it parses fine. For such
an endpoint the config forces streaming - and only for that endpoint:

```toml
[litellm]
custom_llm_provider = "openai"
force_streaming_custom_llm_provider = "openai"
force_streaming_api_base_substrings = ["api.your-endpoint.example"]
```

Those three keys are **derived**, never written by hand. A provider that declares `stream = true` in
`providers.toml` gets the pair written from its own transport and its own `api_base`; every other provider
gets an empty pair. The gate requires `force_streaming_custom_llm_provider` to equal the pinned transport
*and* a substring to match, so the two cannot disagree, and a substring derived from another provider's
host cannot leak onto this one - see "Named model configurations" below.

The substring is matched against the request's `api_base`. An endpoint reached through a proxy is the
reason `stream` is a knob on the provider rather than a value inferred from a host name: the provider
you point at names its own host, and the pair is armed for that host.

Nothing in the mechanism is endpoint-specific. An endpoint that behaves normally needs neither the
workaround nor a guessed budget.

## The envelope shim (opt-in, per provider)

`stream = true` is the fallback, not the fix. An endpoint whose non-streaming reply is **wrapped** - the
real body under one key, as in `{"data": {"choices": [...]}, "success": true}` - can be read as it is,
and `envelope` names that key:

```toml
[providers.mine]
api_base = "https://api.example.com/v1"
key = "..."
envelope = "data"      # NOT with stream = true
```

Streaming costs a review every `reasoning_content` delta pr-agent then discards - `litellm_helpers.py`
accumulates only `delta.content` - and a cut mid-stream loses the whole call. So the two are refused
together rather than composed: a wrapped endpoint does not need to stream, and setting both would only buy
that cost. `envelope` is refused on a transport LiteLLM does not route through the OpenAI client, and
refused for a key the chat-completion body already uses (`choices`, `usage`, `model`, ...) - naming one of
those would make the unwrap produce a body that is not a completion.

**Why the seam is the SDK's parse funnel.** Every OpenAI SDK response passes through
`openai._base_client.BaseClient._process_response_data`, which receives the raw body as a dict before
pydantic parses it. One patch there covers sync and async, re-sends nothing, re-implements no retry, and
leaves the request path untouched - the seam runs *after* the HTTP call, inside `raw.parse()`. The
alternatives were measured and rejected: `OpenAIConfig.transform_response`, `transform_parsed_response_dict`
and a LiteLLM `post_call_success_hook` all run after the SDK has parsed the body, at which point `choices`
is already `None` and the wrapper is gone.

The patch swaps only the body, and only when the client's authority is one the renderer armed, so a body
that already has `choices`, a body whose named key is not a dict, a body whose `choices` is not a list, a
non-JSON body and every ungated host reach the SDK exactly as before. `cast_to` is left alone: it is
already this request's chat-completion model, so the unwrapped body is parsed by the same code path a flat
one takes.

**How it reaches pr-agent without a fork.** `install.sh` writes two files into pr-agent's own tool venv:

```
$TOOL_DIR/pr-agent/lib/python*/site-packages/preflight_envelope.py     the module
$TOOL_DIR/pr-agent/lib/python*/site-packages/preflight_envelope.pth    one line, beginning with `import`
```

`site.py` executes a `.pth` line that begins with `import`, which is how pr-agent's interpreter runs
`install()` at startup with no change to pr-agent. Any other line is not reliably executed - it is treated as
a path, and which spellings a given CPython tolerates is a version detail - so "the files are in
site-packages" is not the property that matters. The line is therefore asserted rather than written
blindly: the installer and the gate both require it to begin with `import`, and both drive it through
`site.addsitedir` and require the import to land.

**What the shim reads.** The host list and the key name come from the rendered config, through
`PREFLIGHT_ENVELOPE_CONFIG`, which the helpers export for the run. Not from a file the shim finds by
scanning a directory: a config dir can hold a previous run's file, and arming on that would unwrap a host
this run never configured.

**Loud, because a silent patch is the failure this exists to prevent.** The seam is a private SDK method,
so an SDK bump can move it with no LiteLLM version change. Three things refuse rather than degrade:

- `install()` verifies the attribute exists and is callable before patching, and raises a `LookupError`
  naming it otherwise. `install.sh` runs that verification with the venv's own interpreter and the venv's
  own SDK, and fails the install if the shim did not apply - including when the SDK it found is outside
  that venv, which would be a patch pr-agent never imports.
- From a `.pth` line, `site.py` prints and then *ignores* every ordinary exception, so `install()` converts
  the refusal into `SystemExit`, the one status it does not swallow. An armed run against a moved seam
  stops rather than reviewing a wrapped reply as an empty one.
- `./scripts/verify envelope` fails when the seam is missing from the installed SDK, and skips with a
  reason only when pr-agent is absent. A recorded fixture cannot stand in for that check, so the two live in
  the same stage as separate assertions.

`uv tool install` replaces the venv, which removes the shim; `install.sh` writes it again on the next run,
and the gate reports the missing seam until it does.

Token budgets matter for a related reason: LiteLLM does not know every model id, and an id it cannot
resolve has no declared context window. `custom_model_max_tokens` is what pr-agent measures the prompt
against instead - without it the run fails rather than reviewing a clamped diff. `max_model_tokens`
clamps the diff; both may be `0` for a model LiteLLM does know, which means "look it up", not "no limit".
`max_output_tokens` caps the reply, and leaving it unset lets the endpoint's own ceiling apply - which a
reasoning model can spend entirely on hidden reasoning, returning truncated output that pr-agent treats as
a failed call and answers with a fallback.

## Named model configurations, and the rendered config

`~/.config/preflight/settings.toml` assigns one profile to the main slot and others to the fallback chain,
each by name. Each profile names its endpoint by a **provider** — an entry in
`~/.config/preflight/providers.toml` (600-mode) holding that endpoint's `api_base` and `key`.

Why a rendered file, rather than the environment-variable layer: a transport can only be **pinned** by a
settings key, `litellm.custom_llm_provider`. A pin that
disagrees with the endpoint is resolved *silently* by LiteLLM — the request goes to the pinned provider's
host carrying that provider's key, with no error and no log line — so the pin and the endpoint have to be
derived from one entry rather than agreed by hand. Rendering is what makes them one entry.

Each run, `settings-render.sh` reads `settings.toml` and `providers.toml`, and writes **one** config to
`$PREFLIGHT_HOME/.pragent.settings.<pid>.toml` - 600-mode, one file per run, and what
`--extra_config_url` points at. The pid in the name is what makes two runs sharing a config dir safe:
neither can read the other's model, endpoint or key. The run deletes its own file from its `EXIT` trap,
and a copy of the last one is left at `.pragent.settings.toml` so a run stays inspectable. It lives in the config dir, which is
outside any repository by default, because `preflight-code` snapshots the working tree with `git add -A`; a
config dir inside one is accepted only when the **directory itself** is gitignored there. The unit is the
directory rather than a list of known file names, because a backup or an editor copy of `providers.toml`
holds the same key under a name no list can predict, and `git add -A` stages it the same. The renderer
asks `git ls-files -o --exclude-standard` over that dir and refuses with any file it names. The helpers run
that check *before* the snapshot as well as at the render: `git add -A` writes a blob for whatever it
stages, so a refusal that only came afterwards would leave the key in `.git/objects`.

**The render's directory is movable; the config's is not.** `settings.toml` and `providers.toml` are always
read from `PREFLIGHT_HOME`. The one file that holds the key is written to `PREFLIGHT_RENDER_DIR` when that
is set, and to a per-run directory under the system temp dir when the config dir cannot be written at all -
a sandboxed `~/.config/preflight` is the case that produced this, and the workaround before it was to copy
the whole config dir somewhere writable, which let the copy drift from the real one. The fallback is
announced on stderr, never silent: it moves a credential-bearing file away from the config it came from.
An explicitly named directory is never a candidate for the fallback - if it cannot be written the run
refuses, because writing the key somewhere the operator did not choose is worse than not reviewing. Every
other property is unchanged: 600-mode, one file per run, removed by the run, and refused when it would land
inside the reviewed repository. That last check asks git about the exact file rather than about the
directory, because a render dir can be an empty scratch directory, and "nothing unignored in here" is true
of it right up to the moment the credential is written into it.

The inspection copy goes in the config dir, and follows `PREFLIGHT_RENDER_DIR` when the operator **named**
one - that is what makes the variable worth setting on a read-only config dir. It does not follow the
automatic temp fallback, which is removed with the run: a copy there would either be discarded or leave a
credential-bearing file behind. The copy is best-effort and never fails a run.

**Every refusal names the next command.** The renderer is read by an agent mid-loop as often as by a person,
and an agent can run a command where it cannot act on "set `PREFLIGHT_RENDER_DIR`". Each refusal therefore
ends with a pasteable line - `cp` for a missing config file, `chmod` for an unreadable one, the two lines to
add for an unassigned `[selection]`, the section and key to change for a config error. The caller's own name
is interpolated, because the renderer is shared. A directory is never suggested: one writable here may not be
writable for the caller, so the render-directory messages give the property (`PREFLIGHT_RENDER_DIR=<that
directory>`) and leave the path to them. Where no command repairs the state - which transport an endpoint
speaks, a mixed-provider chain - the message says so instead of inventing one. `REQ-HOOK-53` asserts the
render-directory messages carry a runnable command, not only the variable name.

**Two files, and nothing else.** `settings.toml` says what the *review* does — which profiles are assigned,
and the review's own pr-agent settings — and `providers.toml` says which *models* exist, what each needs, and
where its endpoint is. They are the only two files: the render starts from a copy of
`settings.toml`, strips the preflight-only `[selection]` table, and adds the model, the endpoint and the
three derived `[litellm]` keys. So a section the renderer does not recognise is pr-agent's business and is
passed through unchanged — which is what makes `settings.toml` the config rather than a subset of one.

Keeping the profiles beside the endpoints is deliberate: a profile is only meaningful against the provider
it names, so the two halves of "how this model is reached" cannot drift apart and a rename lands in one
file.

**What is run-wide and what is per model.** `[pr_reviewer]` is applied by pr-agent to the whole run, so it
is stated once in `settings.toml`; a copy inside a profile is refused, since that would be the same answer
written twice and free to drift. Everything else a profile can set is a property of *its* model — the token
budgets and knobs like `reasoning_effort` — and follows whichever profile is assigned, which is what makes a
profile a complete choice rather than only a model id.

But pr-agent holds one config per process — `get_max_tokens()` and the output-cap resolver both read the
settings and ignore which model is asking — so the assigned profile's values govern every model in the
chain, and a fallback's own values cannot apply while it is a fallback. The resolver says so rather than
dropping them silently, and warns instead of refusing: the profile is valid, and its settings take effect
the moment it is assigned as `main`, which is a switch of one line.

**`[litellm]` belongs to the endpoint.** The section mixes two kinds of key, and the split follows that:
the three preflight *derives* — the transport pin and the streaming pair — come from a provider's
`transport` and `stream`, and are refused inside a provider's own table because a second copy could
disagree with the endpoint. Everything else in the section is a property of the endpoint — callbacks and
their timeout, message logging, prompt-cache points, `drop_params`, a bedrock `model_id` — so it is set as
`[providers.<name>.litellm]` and rendered for the run. A key that is the same for every endpoint stays in
`settings.toml`'s `[litellm]`.

**One endpoint per run.** pr-agent holds one pinned transport and one section of credentials per process, so
`main` and its fallbacks must name the same provider. A chain spanning two is not "half-served" — it is
served entirely by whichever provider is pinned — so the resolver refuses it by name, and refuses a
`provider` that no `[providers.*]` table defines, which would otherwise fall back to another section's host
and key.

**Transport, and which ones can carry an endpoint.** `transport` defaults to `openai` — the
OpenAI-compatible transport, which does not mean the provider is OpenAI. Of the transports pr-agent knows,
only `openai`, `openrouter`, `moonshot`, `ollama`, `huggingface` and `databricks` read an `api_base` from a
config file; the rest take their endpoint from an environment variable or their own default and carry only
a key. An `api_base` on one of those is **refused** rather than written into a section nothing reads, so the
resolver's transport table is checked against pr-agent's own `PROVIDER_SETTING_PATHS` by the `models`
stage — which skips, deliberately and visibly, on a machine without pr-agent, so the check runs where a
key is configured and nowhere pretends to have run.

**No provider prefix is needed in a model id.** With the pin set, pr-agent routes every model to that
transport, and LiteLLM strips a matching prefix — so `model-id-2` reaches the endpoint as written.
A prefix that disagrees with the pin is *not* an error either; it is passed through as part of the model
name, which is why naming the provider on its own line is the supported way to choose an endpoint.

## Grouping a branch's reviews: the derived session id

pr-agent 0.50.0 can stamp a LiteLLM session id onto every request, from the PR URL - which plain-diff
reviews do not have, so the built-in path returns an empty string here and local reviews are grouped not at
all. The renderer derives the id instead, from the reviewed repository's **origin URL and branch** (the
commit hash on a detached HEAD), as a deterministic uuid5. The branch rather than `HEAD` is the key so a
session survives commits on one piece of work; the origin URL rather than the on-disk path is the key so two
clones of the same work group together, and credentials embedded in that URL are stripped first so two
clones with different tokens do not. With no origin remote it keys on the root commit, not the path, which
is neither stable nor leak-free.

It reaches pr-agent as `[litellm] extra_headers`, always as a **JSON string** <!-- doc-path-ok: derived, not a pr-agent key --> because
pr-agent parses `LITELLM.EXTRA_HEADERS` with `json.loads`, so a TOML table there raises at startup.

The header name is `[preflight] session_id_name` in `settings.toml` <!-- doc-path-ok: preflight's own table -->, default `session-id`,
where an empty value disables the injection. The default is one gateway's name rather than a portable
concept - underclass reads that generic ingress name and translates per backend (`x-opencode-session` for
OpenCode Go), while a plain OpenAI-compatible endpoint ignores it - so it is a default to CHANGE for your
gateway, not an assumption that every endpoint honours it. The table is stripped from what pr-agent
receives, because pr-agent reads nothing from it, and it is deliberately not settable from
`.preflight.toml`: a committed file choosing a header name could collide with an authentication header.
The value is also an **account binding** where the gateway supports one (underclass holds a request on the
account its key names for 24h), not only a spending label - which is why the key is a branch: coarser would
pin unrelated concurrent work together.

An explicit value already in `extra_headers` wins - matched case-insensitively, in either the TOML-table or
JSON-string form - and every other header is preserved, so a run that pins its own id or sets an unrelated
header is merged with rather than overwritten. A value that is neither a dict nor a JSON object is refused
by name: silently dropping it would be the "looks configured, does nothing" shape this renderer refuses
everywhere else. The id is a grouping key, not a secret - an observer who can guess the origin and branch
can recompute it, and that is the accepted trade, since a random id would not group and a salt would be
operator configuration the bundle does not have. `REQ-HOOK-29` and the `models` stage assert the injection
reaches the rendered config, that `session_id_name = ""` disables it, and that each refusal fires.

## Secrets

- Live in `~/.config/preflight/providers.toml` (`chmod 600`), one `key` per `[providers.*]` entry.
- They reach pr-agent only through the per-run rendered config, which is 600-mode and one file per run:
  `$PREFLIGHT_HOME/.pragent.settings.<pid>.toml`, or the same name in `PREFLIGHT_RENDER_DIR`, or in a
  per-run temp directory when the config dir is read-only. The copy left at `.pragent.settings.toml` is the
  same content. All of these are outside any repository, or the renderer refuses (see above).
- Nothing is written into the pr-agent package: the rendered config carries the section pr-agent reads, so
  no file is edited there.

The key is never placed in the shell environment.

## Enforcing the review: the commit hook

The loop is only as good as remembering to run it, so the bundle ships a hook (in `src/githooks/`) that a
repo commits into its own `.githooks/` and enables with `git config core.hooksPath .githooks`.

### It verifies; it does not review

The hook **never runs `preflight-code review`**. It cannot: `pre-commit` runs *before* the commit exists, so a
worktree-scope review would hash content that only *becomes* the commit, and a head-scope review hashes the
*parent*. There is also no way to invoke a run and then return to grade it, and review flags change the
result without changing any hash. So the hook only checks a review that already happened.

It also never reads `preflight-code review`'s exit code as a verdict: in plain-diff mode `review` exits `0` even
when it finds 20 issues (it returns `1` only for a tool failure). The verdict comes from `preflight-gate`'s
rules, which `preflight-code` records in `review.meta.json` at review time.

### What it compares, and why content and not time

`preflight-code review` snapshots the **worktree** (`read-tree HEAD` + `add -A` in a temporary index) and hands
that diff to the model. It records the tree of exactly that snapshot in `review.meta.json` as
`reviewed_tree`, captured on the same temp index - so it is a true record of what the model saw, rather than
a later recomputation.

At commit time the hook computes the **staged** tree (`git write-tree`) and compares:

```sh
git diff-tree -r -M -z --diff-filter=ACMRTU --name-only "$reviewed_tree" "$staged_tree"
```

Empty output means every path being committed matches the reviewed tree. Anything printed names a path
that is being committed but was never reviewed.

The filter must be `ACMRTU`, not `AM`. With rename detection on, a moved file is neither added nor
modified, and a changed file type (regular file to symlink, say) is `T` - so an `AM`-only filter reports
**nothing** for `git mv auth.py auth_disabled.py` or for a file swapped for a symlink, and both would
commit unreviewed.

A second comparison picks up removals, because deleting reviewed code is how a guard disappears
unnoticed:

```sh
git diff-tree -r -M -z --diff-filter=D --name-only "$reviewed_tree" "$staged_tree"
```

### Why every listing uses `-z`

Without `-z`, `--name-only` **quotes** any path that needs it - wrapping it in double quotes and
backslash-escaping it - and `core.quotePath` cannot turn that off for the characters that matter (it only
controls bytes above `0x7f`). A quoted name is not a path: handing `"q\"uote.py"` back to git asks about a
file that does not exist. The deletion discriminator below does exactly that, so a reviewed tracked file
named `a"b.py`, `c\d.py` or `café.py` looked like an untracked scratch file and **its deletion committed
unreviewed**. `-z` emits the raw name NUL-terminated, and the names are then handled as bytes rather than
through the shell.

The same reasoning rules out the obvious alternative for the deletion check - `git cat-file -e "HEAD:$path"`
per candidate - for a second, independent reason: interpolating a path into a git argument is exactly the
operation that breaks on a quoted name, and a **gitlink** (submodule) is not a blob, so `cat-file -e
"HEAD:sub"` fails for it and a reviewed submodule removal counted as "not tracked at HEAD" and slipped
through unreviewed. HEAD's paths are read once instead, which lists gitlinks like any other entry:

```sh
git ls-tree -r -z HEAD   # "<mode> <type> <sha>\t<name>", split on the first tab
```

The comparison is **content-based, not time-based**, so there is no clock skew and no expiry window to
reason about: a review counts exactly while the content it covered is what is being committed.

### Why containment, and not the two obvious alternatives

Both alternatives were measured on a real repo rather than reasoned about:

| Situation | strict equality | **containment** | superset |
|---|---|---|---|
| Edit a file after review, then stage | blocked | blocked | blocked |
| Stage a brand-new, never-reviewed file | blocked | blocked | **passes - unsafe** |
| Delete a reviewed tracked file (`git rm`) | blocked | blocked | **passes - unsafe** |
| Rename a reviewed file away (`git mv`) | blocked | blocked | **passes - unsafe** |
| Swap a reviewed file for a symlink | blocked | blocked | **passes - unsafe** |
| Delete a reviewed file whose name git would quote | blocked | blocked | **passes - unsafe** |
| `git commit -a` with an untracked scratch file | **blocked - breaks a common idiom** | passes | passes |
| Commit a subset of the reviewed files | blocked | passes | passes |
| Delete, rename or retype as the review covered it | passes | passes | passes |

- **Superset** (merely require the reviewed tree to cover the staged tree) is unsafe: it lets a brand-new,
  never-reviewed file through, and equally lets reviewed content be deleted, renamed or retyped untouched
  by any review.
- **Strict equality** breaks `git commit -a`. `-a` stages tracked modifications but not untracked files,
  while the snapshot includes them, so any non-ignored scratch file or build artifact makes the trees
  differ and the commit fails. That is a common workflow, not a corner case.
- **Containment** is the rule: every path being *committed* must equal that path in the *reviewed* tree.
  Reviewed content that is not being committed is ignored.

`D` records need one refinement, and it matters. The comparison runs **reviewed -> staged**, where a `D`
means "in the reviewed tree, absent from the staged tree". Two very different things produce that:

- a **tracked file being deleted** - reviewed content going away, which is a change the reviewer never
  saw and is exactly how a guard is removed without being noticed, so it is **blocked**; and
- an **untracked scratch file** that was in the snapshot (the snapshot includes untracked files) and is
  simply not being committed - blocking that would break `git commit -a`, the very thing this rule
  exists to preserve.

The discriminator is `HEAD`: a `D` path that `HEAD` knows is tracked content genuinely being deleted; a
`D` path `HEAD` does not know was never part of the commit's history. Only the former blocks.

Note what containment does **not** permit: committing only part of a reviewed *file* (for example the first
half of its new content) is blocked, because that intermediate version was never reviewed. Deleting a whole
reviewed file is blocked too, for the same reason. A deletion or rename that is *included in the review*
passes normally - re-reviewing is the intended way to accept a removal.

### The first commit is not enforced

A repository with no commits has nothing to protect: the commit being made *is* the initial content, and
`preflight-code review` cannot run at all before a first commit exists (it needs `HEAD` to diff against, and
exits 3). Blocking there would deadlock adoption - the hook could never be installed before the commit
that installs it. So with no `HEAD` the hook allows the commit and says it is not enforced.

### The state it needs, and the state it deliberately does not have

`review.meta.json` inside the artifact dir is the single source of truth. `.preflight/` is **not deleted**
by the hook: leaving it in place lets a blocked review be inspected, each run refreshes it, and deletion
would buy nothing anyway - if someone acts on stale findings the content changes and the comparison fails,
and if they change nothing the recorded verdict was already `fail`.

### The run history, and why it is additive

A run destroys its predecessor's output: `preflight-code` removes `review.json`/`review.md` before launching
pr-agent, because phase 1 of the review wait polls for `review.json` and a stale file would make that wait
return immediately with the **previous** run's counts. That removal is load-bearing, so the run it removes
is preserved beside the fixed paths instead - each run is archived under `runs/<UTC start>-<pid>/`, with a
`run.json` (start, finish, duration, `stopped`, artifacts, gate verdict), a `run.log` holding pr-agent's
log records (normalised from both loguru 0.7's offset-less timestamp and 0.8's `+HH:MM` offset, with
ANSI escapes stripped and the rendered review dropped), and copies of that run's artifacts. Every command
is archived, not only `review`.

The fixed paths keep meaning "the latest run", and that is the point rather than a convenience: the commit
hook reads `.preflight/review.meta.json` and `preflight-gate` reads `.preflight/review.json`, both by name,
so a history that moved them would break the enforcement path it exists to serve. Nothing prunes the
history - an append-only directory cannot lose a run to a retention bug, and the operator can delete a
directory deliberately.

The record is written from the existing `EXIT` trap, and only a run that SUCCEEDED is archived. The
output path is removed *before* the launch for every command, not only for `review` (where the removal is
separately required, so phase 1 waits for this run's artifact): description.md / improve.md / answer.md
are written only when pr-agent actually produces them, so without the removal an agent that exits 0 having
written nothing would leave the previous run's file in place - and archiving on "the file exists" would
file it, and record it in `run.json`, as this run's output. With the path cleared, a file present at
archive time is provably this run's. That is also the limit of the guarantee, and it is worth stating:
the clearing protects against a *previous* run's file being mistaken for this one's, not against this
run's own partial output, which is left at the fixed path for inspection. So an artifact at the top level
belongs to the most recent run that wrote one, which may not be the most recent run - the history under
`runs/` is the thing that records completed runs and nothing else. The gate verdict comes from the
sidecar this same run wrote, so it too is only ever the current run's. And a run that wrote nothing
leaves no directory, because an empty one reads as a run whose artifacts went missing.

Consequently the hook is **strictly read-only**: it never touches the index, `HEAD`, the working tree, or
the artifacts. It needs no per-run state of its own.

One limitation follows from that and is worth stating plainly: the recorded verdict is **not
tamper-evident**. `review.meta.json` is an ordinary file, so anyone who can edit the working tree can edit
it too and fabricate a `pass`. The hook defends against the realistic failure mode - a review being skipped
or stale - not against a determined author who is willing to write their own sidecar. Making the verdict
trustworthy needs a party that can sign or re-derive it (server-side review state, or a check that runs
where the author has no write access), which is a different layer than this hook.

### Worktrees

A commit can only be verified once it exists, so enforcement is inherently about the commit you are
*making*. Two consequences:

- Use a **relative** `core.hooksPath`. An absolute path points every worktree at the hooks directory of
  whichever checkout it names, instead of the worktree you are in.
- `git rev-parse --git-path preflight/` resolves per worktree, but the hook does not need it: the artifact
  dir is a working-directory path, so it is already per worktree, and each worktree is reviewed and
  committed independently.

## Where a review's time goes (the reasoning budget)

A review is one model call, and most of it can be **hidden reasoning** - tokens the model deliberates with
and discards. The artifacts do not split that from the text: `review.json` carries `usage` totals and
`review.md` repeats them in its run-details footer, but neither separates reasoning from findings. The
footer's "out" count is therefore the only evidence, and it can be an order of magnitude larger than the
text that reached `review.md` - so a slow review looks like a slow provider when it may be reasoning
volume. [`measurements.md`](measurements.md) has the figures.

The lever is `[config] reasoning_effort`, and pr-agent forwards it **only** to a model its bundled litellm
metadata calls reasoning-capable. An id that table does not know is read, logged, and never sent - the
escape hatch is `[config] additional_reasoning_effort_models`, naming the id explicitly, and the two are
only useful together.

The bundle does not set `reasoning_effort` (it stays pr-agent's `medium` default), but it no longer lets
the lever go inert: when a profile sets `reasoning_effort`, the renderer registers that profile's model in
`additional_reasoning_effort_models` automatically, so a configured effort reaches the provider instead of
being read, logged and dropped. `additional_reasoning_effort_models` is a derived key - set anywhere, it is
refused by name and the render's value wins. A probe of the constructed request confirmed the previous
behaviour: without the registration, adding `reasoning_effort` produced a byte-identical payload. The
measurements and the symptom are in `docs/runbooks/troubleshooting.md`.

There is deliberately **no sampling pin**, and it is inert anyway: `config.temperature` (upstream default
0.2) and `config.seed` (default -1, i.e. unset) are left alone, and the endpoint measured here ignored
`seed` even when set. Reviews therefore sample freely - the stated limit of `new=N/M`. The probes that
established this are in `CHANGELOG.md`.

## Deterministic risk checks

pr-agent 0.51 runs deterministic risk checks locally over the diff (`pr_agent/algo/deterministic_risk.py`)
with no model call. They flag sensitive paths (CI workflows, dependency manifests and lockfiles,
Dockerfiles, Infrastructure-as-Code, migrations, CODEOWNERS) and risky change shapes from line-based
regexes over added and removed lines: destructive SQL, credential and password assignments, cache
mutations, removed configuration defaults, and removed function lines. The removed-function rules match
any removed `def`/`function`/`func`/`fn` line, so moved functions and signature changes are reported as
`risky_shapes` alongside genuine removals.

The checks are **on by default** (upstream `enable_risk_checks = true`); `config/settings.toml.example`
lists the key commented at upstream's value, so the bundle does not freeze it. Their findings render as a
risk row in `review.md` and as the `risk_checks` object in `review.json`. Neither `preflight-gate` nor
`preflight-code`'s summary line reads `risk_checks`, so the checks are **informational**: they do not
affect the verdict and do not converge the loop. Disable them with `[pr_reviewer] enable_risk_checks = false`
in `settings.toml` (or `.preflight.toml`); `sensitive_paths` and `extra_risky_shapes` adjust what is
flagged.

## The gate

`preflight-gate` is a small check over `review.json`. It needs `python3` for the TOML policy and
`git rev-parse --show-toplevel` (with a cwd fallback) to find the repository's `.preflight.toml` wherever it
is invoked from:

| Exit | Meaning |
|---|---|
| 0 | pass |
| 1 | a key issue on non-documentation |
| 2 | security concerns present |
| 3 | no review found |

Findings carry no severity field from the model, so the gate derives a tier from each finding's
`relevant_file`: a documentation **file type** (`.md`, `.markdown`, `.rst`, `.adoc` by default) is
**advisory** - printed and tagged, and never fatal on its own, so a doc typo cannot block a commit
by itself; `security_concerns` still fails - and everything
else, including a finding with no file, is **blocking**. The path is normalised before it is matched
(real payloads carry a trailing newline in `relevant_file`, and a naive `endswith('.md')` would classify
those as code).

The gate decides on `security_concerns` and blocking findings, and on nothing else. `risk_level` and
`estimated_effort_to_review` are **reported** - `preflight-gate` prints them and `preflight-code review` repeats
them - but no verdict depends on them; `merge_recommendation` is reported on `preflight-code`'s summary line
only, because the gate has no field to print it from. `risk_level` measured unstable across
identical content (the figures are in [`measurements.md`](measurements.md)), and a gate that fails a commit
on an unstable value is a loop that re-runs a full model call to get a different answer rather than a
different change. `merge_recommendation` is conditional on `require_merge_recommendation`, which the bundle
leaves off, so it is usually absent and always `n/a` - a rule on it could not fire.

A finding's tier is always printed, and it is kept consistent with the verdict: with `doc_blocks` a
promoted finding prints `[blocking]`, and with `allow_issues` a waived one prints `[waived]` and is
counted, because a label that disagrees with the exit code is worse than no label. For the same
reason an empty entry anywhere in `doc_suffixes` invalidates the whole list rather than being
dropped with the rest applied - a list the writer got wrong is one value.

The rule is keyed on the **file type, not the directory**: executable code under `docs/` (a Sphinx
`conf.py`, a build script) keeps blocking, so the tier cannot be defeated by where a file sits. `.txt`
is deliberately not in the list: `requirements.txt` and `constraints.txt` are dependency manifests, and
a finding such as "this pin is vulnerable" must keep failing the gate. `.mdx` is out too, being
Markdown plus executable JSX. The remaining cost is the safe direction - an unusual prose extension is
treated as code and blocks.

**The tier is a heuristic over model output, and this is its limit.** `relevant_file` is produced by the
same model being gated, so a finding whose path is mislabeled as documentation is tagged `[advisory]` and
does not block. The gate cannot detect that on its own: it reads `review.json`, not the diff, so it has
no independent list of changed files to check the path against. The fail-safe direction bounds the blast
radius - an absent or unrecognised path blocks - so the exposure is a model that names non-documentation
as documentation, not an ordinary code finding.

## The gate's policy file

Every gate tunable has a built-in default, so the gate needs no config to run. It is read from a `[gate]`
table in two optional TOML files - `$PREFLIGHT_HOME/settings.toml` (machine-wide), then `.preflight.toml`
at the repository root (repo, overriding) - and the `PREFLIGHT_GATE_*` environment variables override
both, so a one-off invocation needs no edit. The table is stripped from the rendered config: pr-agent reads
nothing from it. Keys: `doc_suffixes` (list), `doc_blocks`, `allow_issues` (bools).

**One rule, one place.** A value that is present but invalid is *reported* and the value already in
force is *kept*. Every key names only how to validate its own value; the warning, the fallback and the
precedence are not per-key, so a new key cannot invent its own failure behaviour. That is deliberate,
because the alternative - drop the key, or fall back to a hardcoded default - silently changes
enforcement, and this class recurred once per key while each had its own setter. The environment is
applied through the same validator, so a one-off override cannot behave differently from the file value
it replaces, and validation happens per value and left to right, so a bad value in the repo-local file
cannot mask a valid one from the home file.

| Situation | What happens |
|---|---|
| A value that is present but invalid - `doc_blocks = "ture"`, a non-string suffix, or a boolean given as a number other than the `0`/`1` mirror | warns, naming the key and the reason, and keeps the value already in force. The `0`/`1` restriction matters: "any non-zero number is true" would let `allow_issues = 2` disable the key-issue check, which is the unsafe direction |
| A suffix entry | validated against one WHITELISTED shape - a leading dot and a few name characters - rather than a list of rejected cases. A dotless `"txt"` is normalised to `.txt` (matching it raw would also match `notes.baktxt`, and the normalisation is reported); a path fragment, `.`, an empty string, or a non-string entry is invalid, and the previous list stands. The whitelist is the point: a blacklist of rejected inputs is unbounded, and every one of these was a bug found in turn |
| An unknown key | warns; a typo'd key name is how a policy looks configured while doing nothing |
| A key that is absent | nothing to say: the built-in default, or the value already in force, stands |
| A malformed (unparseable) config file | warns and falls back. A crash is a non-zero exit, which the commit hook reads as "the review did not pass" |
| A config file that is present but unreadable | warns and falls back; only an *absent* file is silent |
| A `tomllib`-less interpreter (Python < 3.11) | no file is read; a present file warns, because a hard dependency would leave the gate unable to run, and it fails closed |
| The repo-local filename | `.preflight.toml` at the repository root, not under `.preflight/` - pr-agent owns that directory via `--output`/`--json-output`. The same file carries the repository's review overrides, so one committed file holds every setting a repo can change |
| The trust boundary | a committed `.preflight.toml` can relax enforcement (`allow_issues`, wider `doc_suffixes`) without the operator setting anything. That is accepted, not overlooked: the hook is a local pre-commit check on the committer's own work, and a committer who wants to skip it already has `git commit --no-verify` / `PREFLIGHT_SKIP=1`. It is not a boundary against a hostile repository, and it should not be relied on as one |

Because the tier and the key-issue opt-out are what decide a verdict, the config file is not cosmetic: a
policy that silently failed to load would leave a repo believing its rules were in force. `REQ-HOOK-39`
pins the precedence in both directions and the rule above, driven from a table: one row per key, with
the two wrong behaviours - dropping the key to a hardcoded default, or applying the invalid value -
chosen so that each row's exit code differs from both. A new key needs a row there rather than another
bespoke assertion.

`preflight-code review` runs the same check to record `gate.verdict` in `review.meta.json`, so the commit hook
and the gate can never disagree about what counts as a pass.

## Reviewer context: the `Code review` section of AGENTS.md

A reviewer cannot tell a deliberate, documented trade-off from an oversight, so it reports the
trade-off - the `.preflight.toml` trust boundary has been raised as a finding several
times, and each time the answer was the same. The fix is to hand the reviewer the repository's own
facts, and AGENTS.md is where they go: it is the convention most coding tools read and pr-agent's own
default `repo_context_files` entry, so no team maintains a second file.

A heading whose text starts with `Code review` - any level - is extracted and sent **alone**, so a long
AGENTS.md does not follow the reviewer into the prompt. `#`-style (ATX) headings only, which is what
the convention uses, matched as CommonMark defines them: up to three leading spaces, then the hashes,
which must be followed by a space or end the line - otherwise a `#!/bin/sh` or `#hashtag` line would read
as a heading and end the section. Fences are CommonMark-correct too, so a closing fence carries only
whitespace after the run and a tagged fence inside a block stays content. A Setext heading (text
underlined with `===`) is not matched at all; in every unmatched case the whole file is sent, which is
the safe direction - but it does defeat the bound, so the limitation is stated rather than implied. The extraction skips fenced code blocks: a
shell comment at column 0, or a fenced example containing a heading, would otherwise be read as the
section boundary and silently drop every fact after it - the failure this channel exists to prevent. With no such heading the **whole file** is
sent: how much context to hand over is the repository's choice, not the harness's. `PREFLIGHT_CONTEXT_FILE`
names a different file. The summary line reports `context=AGENTS.md (Code review section)` or the plain
filename, because a review that was given the repository's facts is not the same review as one that was
not, and nothing else in the output distinguishes them.

**The mechanism, and why it is not pr-agent's own.** `repo_context_files` looks like the right feature
and is architecturally dead here: the plain-diff provider implements neither `get_repo_file_content` nor
`get_repo_context_ref`, so `build_repo_context` returns empty for a `--stdin` run. The `[artifacts]`
channel does reach `pr_reviewer`, so it carries the file. It composes into the same prompt slot
`extra_instructions` occupies - which is why `[pr_reviewer]` still does not set that key (see
`CHANGELOG.md`).

**Everything for it must come through the environment, not `config/settings.toml.example`.** pr-agent calls
`inject_artifact_context()` from `cli.py` *before* `apply_repo_settings()` loads `--extra_config_url`,
so an `[artifacts]` section there is read too late: `enable`, `target_tools` and `artifact_label`
resolve from the environment and defaults first. The helper therefore
sets `ARTIFACT_PATH`, `ARTIFACT_INSTRUCTIONS` (both first-class env keys) and `ARTIFACTS__ARTIFACT_LABEL`
(dynaconf's `SECTION__KEY` form), and CI asserts that `[artifacts]` stays OUT of the config file so a
future edit cannot reintroduce a setting that looks configured and does nothing.

**Facts, not verdicts.** The file carries *facts* - architecture, accepted trade-offs, known limitations -
never verdicts: never "do not report X". Suppression is what the tier and the gate's opt-outs are for, and a
context channel that can silence findings is a trust boundary in disguise. And it is read from the
**working tree**, not the base branch, which is the opposite of what pr-agent and Codacy do with their
config files; they read from the default branch so a change cannot edit its own reviewer instructions.
That is deliberate here: this is a local pre-commit harness, the file is committed and therefore part of
the diff under review, and it is repo-controlled in exactly the way `.preflight.toml` is - not a
boundary against an untrusted repository.

**What it does not fix.** Missing facts are only one cause of a wrong finding. A model that misreads
context it already has - the shell-quoting false positive, where `cat <<'EOF'` was in the diff - is a
different failure, and no amount of added context addresses it.

## The snippet is adapted, not copied

`AGENTS-review-snippet.md` is not a file to paste verbatim. It is the union of what every consuming
repository might need, and a repository that has already installed the bundle needs less than that: the
installation recipe, the hook-adoption recipe and the upgrade instructions are all worth exactly nothing
once they have been run once, while every line that stays is read by an agent on the next change. A
consuming agent that dropped the install instructions rather than pasting them was reading the file
correctly.

So each section carries a class - **required** or **setup** - and the class is what decides whether it
survives. The split is not cosmetic: it exists because the alternative is a file that grows monotonically
in every repository that adopts it, and because "which of these facts is load-bearing" was previously left
to whoever happened to be pasting.

Boundaries make the classification safe rather than merely permitted:

- **`required` means the loop is not correct without it**, and those facts are to be kept as written. A
  paraphrase of a fact about the installed helper is a fact that drifts from the helper - the same failure
  the one-fact-one-file rule exists to prevent, applied to prose the bundle does not control.
- **The hook's *behaviour* is required even where its *recipe* is setup.** Adopting `.githooks/` is a
  one-time step, but what the hook does when it blocks - containment, not equality; content, not time; a
  deletion blocked until a review covers it - is what makes a refusal explicable to whoever hits it, and
  it cannot be recovered from the recipe above it. The same holds for `core.hooksPath`: it is local config,
  so a clone does not inherit it, and a repository that dropped the step without replacing it enforces
  nothing while still looking installed.

Round economy is required for the same reason, and it is the one that looks like advice. The habits in
that section are what keep the loop's round count down, and the round count is the loop's whole cost: a
repository that dropped them keeps a correct-but-slow loop, which is the failure the completeness work
exists to prevent. Process guidance that pays for itself in rounds is not optional material.

`scripts/verify`'s `snippet` stage enforces that the section list and the classification table agree: a
section added without a row, a row naming a heading that no longer exists, or a table that classifies
everything the same way each fail the gate. The table is the whole interface, so a section it does not
mention is a section with no instruction.

## Making one review report everything (why the loop converges)

The loop is `review → fix all findings → re-review`. It is only as good as the claim that *one* review
reports *all* findings, and that claim has two independent failure modes. Both show up the same way - an
agent fixes a finding, re-runs, and gets handed a fresh one - so the two are easy to mistake for each
other, and fixing only one leaves the loop slow.

**The model returns few findings.** `pr_reviewer.num_max_findings` caps how many are returned (upstream
default 3). `config/settings.toml.example` raises it. It does not set `pr_reviewer.extra_instructions`, so pr-agent's
reviewer prompt is sent unmodified - including its own guidance to prefer not reporting over guessing, and
its schema's "an empty list is acceptable". See `CHANGELOG.md` for why that text is gone.

That cap is a prompt instruction, not a hard truncation: pr-agent does not slice the merged list (checked
against its source - the value feeds the prompt and one resolution heuristic only). It is still a bound,
so "everything" means "everything within the cap"; a diff with more findings than that would need the
number raised. The point of the setting is that the cap stops being the reason a review reports one issue
at a time.

**The model was shown only part of the diff.** This is the half `num_max_findings` cannot fix: raising a
cap on *returned* findings does nothing if the diff itself was pruned before the call. When a diff exceeds
the token budget, pr-agent prunes files and reviews the first patch, so a "complete" review covers a slice
of the tree - and a later run, against different content, surfaces findings that were there all along.

This bundle does **not** compensate by chunking. `pr_reviewer.enable_large_pr_chunking` would split the
diff, review each chunk within `max_number_of_calls`, and merge the per-chunk results
(`algo/review_merge.py` upstream) - but it is left off deliberately, so an over-budget diff costs exactly
the one AI call an ordinary diff costs and the pruning is **reported** instead of hidden. That report is
the mechanism: pr-agent appends a coverage footer whenever it left files out OR clipped patches mid-file,
and this is independent of chunking (verified against `pr_reviewer.py`, which emits the footer after the
chunked branch), so the footer arrives whether or not the diff was split. `preflight-code` matches the
footer's SHAPE rather than its wording, because pr-agent carries one explanation per cause and rewords
them between releases - a literal sentence retires the marker for the footer that replaced it, and a
retired marker reports a partial review as a complete one.

The other fields the bundle leaves off are in the same family, because asking for a field changes the
schema the model is sent. `require_merge_recommendation` gates `merge_recommendation` in pr-agent's reviewer
prompt, and the bundle leaves it off, so a review carries no merge recommendation to read. `preflight-code`'s
summary line therefore reports `merge=n/a`, and the gate never decides on it: what it decides on is
`security_concerns` and the blocking key-issue count.

Whatever is left uncovered after that is reported rather than hidden. pr-agent appends a coverage footer
to `review.md`, and `preflight-code` repeats it on the summary line as `coverage=PARTIAL ...`. That line exists
because the summary is what an agent actually reads: `issues=1` on a partial review means "the other files
were not looked at", not "the change is nearly clean". Silent partial coverage is the failure this whole
section guards against - the same shape as the base-resolution and gate failures above, where an
inability to check was indistinguishable from a pass.

The marker is reported in **every** scope. It was once gated on the branch scopes, on the reasoning that a
pending-commit diff is far below the token budget - true of ordinary changes, and false of a large one (a
generated or untracked file before the first commit). Since the bundle does not chunk, pruning is what
pr-agent does to an over-budget diff, so a commit-scope review of a slice printed a clean summary line with
nothing else saying the rest was never read. `REQ-HOOK-43` drives that path through the real helper.

Detecting that footer is harder than it looks, because the file being searched is model-generated prose
that may legitimately *discuss* coverage - and a review of this very feature did exactly that. Text
matching alone cannot win, because the model can reproduce the footer's words while explaining them; one
phrase, two independent substrings, the contiguous sentence, and searching only after the review table
each false-positived or was too weak in practice. What the marker actually keys on is the footer **as
pr-agent emits it**: a horizontal rule, the header, the sentence, and then the generated file bullets.
Reproducing all of that is a much narrower accident than quoting a sentence, and the search is
additionally restricted to the text after the review's last `</table>` (findings render inside the table;
the footer is emitted after it).

The match spans the rule and the bold header with a wildcard rather than naming pr-agent's emoji, for two
reasons: the read is deliberately lenient (so the counts survive a non-UTF-8 `review.md`), and that same
leniency rewrites an invalid emoji as U+FFFD - so requiring the emoji meant the marker could never fire on
exactly the file it was written to tolerate. Nothing non-ASCII is needed to discriminate, so nothing
non-ASCII is required.

Two honest limits. It is still text matching, so a byte-faithful copy of the emitted footer is
indistinguishable from the footer. And the structural half - searching only after the review table -
assumes plain-diff mode emits that table; if a future output shape drops it, the restriction goes inert
and the emitted-structure match carries the decision alone. Neither failure direction is acceptable, so
both are tested: a miss retires the marker and a partial review reads as complete, while a spurious
`PARTIAL` fires it on a complete one and teaches the reader to ignore it. Treat the summary line as a
pointer to the authoritative signal, which is the footer in `review.md` itself.

pr-agent 0.49 also writes a structured `coverage` object into `review.json` -
`{files_not_reviewed, files_partially_reviewed}`, the two lists the footer is rendered FROM - and the
marker reads it as a second signal. Either signal fires it: they normally agree, and where they disagree a
missed partial review is the failure that matters, so a "complete" answer from one cannot veto the other.
The object is what makes the marker survive a reworded footer, and it still works with
`enable_review_coverage_footer = false`. A package that writes no object (0.48 and earlier) is unaffected:
the footer is then the only signal, which is why it stays. `REQ-HOOK-52` checks that the keys pr-agent
emits are the keys the summary block reads, so a rename upstream fails a case instead of retiring half the
marker.

CI checks the marker against the footer literal from pr-agent's source and against the near-miss shapes
that must not fire, and `tests/run.sh` `REQ-HOOK-28` re-checks it against the **installed** pr-agent's own
footer source (skipping where the tool is absent), which is also where the table assumption is exercised
against real output.

The real budget lever is `config.max_model_tokens` / `custom_model_max_tokens`: raise those and the whole
diff fits in a single call. The bundle does not chunk the diff to reach that; see the section on the
output cap below for what it does instead.

## Which model answered, and the output cap that decides it

`config.model` is not necessarily the model that answered. pr-agent tries `config.model` first and only
then each entry in `fallback_models`, recording the winner in the run details - and the run details reach
`review.md` as prose, not as a field in `review.json` (the plain-diff JSON carries `review`, `usage` and,
from 0.49, `coverage` - no model field). So the bundle reads the line pr-agent writes and repeats it on the
summary line:

```
preflight-code: issues=0 security=No risk=n/a merge=n/a effort=3 tokens=84055 model=FALLBACK (the configured model did not answer - see review.md)
```

This exists because the failure it reports is invisible in every other way. A review produced by the
fallback model looks exactly like a review produced by the configured one - `issues=0` reads as clean, the
gate passes, and nothing in the artifacts says the model this install was set up for never answered. That
is the same shape the rest of this bundle guards against: an inability to check that is indistinguishable
from a pass. It is reported rather than fatal because a fallback answer is still a review; the reader needs
to know what produced it, not to be blocked.

**Why the fallback engages at all: the output cap.** `max_output_tokens` unset means the *endpoint* chooses
the ceiling, and an endpoint that picks a low one creates a failure that looks like nothing: a reasoning
model spends the whole allowance thinking and returns truncated YAML, which does not parse, which pr-agent
treats as a failed attempt and hands to `fallback_models`. The bundle therefore sets `config.max_output_tokens`
explicitly - the measured values and the method are in [`docs/measurements.md`](measurements.md), not
repeated here. This is also why the key is asserted in the `config` stage: dropping it silently restores
the endpoint's ceiling, and the only visible symptom is that the configured model stops answering.

Note the interaction with the budget above: the output cap is *reserved* from `max_model_tokens` when the
diff is fitted, so the cap and the window have to leave room for the diff between them. Setting the cap equal to the
window would prune the diff, which is the failure the budget section exists to prevent.

## Why the loop converges: new findings, not a clean review

The loop is `review → fix → re-review`, and the section above makes one review report everything it was
*shown*. That is necessary but not sufficient: a loop can satisfy it and still never end. The failure is
not that the reviewer misses bugs - it is that a reviewer reading a diff **cannot tell a deliberate,
documented trade-off from an oversight**, and each round necessarily reviews the code, comments and docs
the previous round wrote. Re-running therefore produces findings that were already considered, arriving
as fresh issues because a single review has no memory of the last one. Chasing those is what turns the
loop into a treadmill, and it is expensive: a round is a full model call.

The fix is to make the distinction mechanical and put it on the line the agent already reads. Each run
compares its findings against the previous run's (saved before the artifacts are overwritten) and reports
how many are new:

```
preflight-code: issues=2 security=No risk=low merge=review carefully effort=3 tokens=71791 new=0/2 (unchanged since the previous review: judge each, do not re-fix blind)
```

`new=N/M` means N of the M findings were not in the previous review. Identity is the tuple pr-agent
itself uses to dedupe - `(relevant_file, issue_header, issue_content)`, whitespace- and case-normalised -
so a different issue in the same file is still new while the same sentence is not.

There is **no sampling pin**: `config/settings.toml.example` sets neither `config.temperature` nor `config.seed`, so
each review samples freely - the stated limit of `new=N/M`. The prompt is fixed, which
is what makes a re-review tend to reproduce its wording, but a paraphrase is a normal outcome rather than
a bug - and it is why a reworded repeat can still read as new. `[config] seed` (a positive integer, which
also pins temperature to 0) is the lever if that instability ever needs removing; it is left unset
deliberately, because pinning can cost finding coverage, and shrinking what the loop finds is the worse
failure when the judgement step already exists to handle a repeat.

`new=0` is the stopping signal: **judge, do not re-fix**. Each finding is one of these, and only
the first is work:

| The finding is | What to do |
|---|---|
| a real defect | fix it - this is the case the loop exists for |
| already answered (a limit, trade-off or alternative the code/comment/docs already address) | write the reasoning down once if it is not recorded, and do not rewrite the design to satisfy a preference |
| wrong | say so; `preflight-gate` is the check, not agreement with the model |

Two rounds of `new=0` is the hand-off point, whatever remains, with the judgements recorded in the pull
request so a human sees the reasoning instead of the loop's history.

**The honest limits.** This is text matching over model output, so a lightly reworded repeat can still
count as new - the count is a strong hint, not a verdict, and the `new=` field is absent on a first
review or when the previous one is unreadable (judge the findings yourself then). It also compares
against the previous *run*, not against what you decided: deferring a real finding (judged wrong, or out
of time) makes it look like a repeat next round, which is why the hint says *judge*, not *done*. And the
signal is only as good as the reviewer's wording being stable - a provider whose model paraphrases freely
gets less from it, which is why the identity key is the reviewer's own rather than a fuzzy match we
invented.

A related hazard, and the reason the loop must not be driven blindly: `preflight-code review` has been observed
completing a review and writing its artifacts, then **never exiting** because pr-agent's post-run
callback drain blocked on a stalled socket. The artifacts are complete and correct - only the exit hangs -
so a scripted loop that waits for the process would stall forever.

`preflight-code` handles that itself rather than leaving it to the reader. The review runs as a background job,
and the counts are read from `review.json` as soon as it exists - *before* waiting for pr-agent - so a hang
cannot hide `issues=`/`new=`/`coverage=`, which is the signal the loop stops on. The wait is then split:
`PREFLIGHT_SHUTDOWN_WAIT` (default 120s) bounds only the tail *after* the artifact was written, and when
it expires the helper says so, stops the process, and still succeeds, because the review is complete and
`preflight-gate` is what decides the verdict.

Boundaries are deliberate here, and each replaces a specific wrong answer:

- **Both phases are bounded, and neither bound is short.** Phase 1 (`PREFLIGHT_REVIEW_WAIT`, default
  3600s) covers the review itself; phase 2 (`PREFLIGHT_SHUTDOWN_WAIT`, default 120s) covers only the tail
  after the artifacts exist. Phase 1 exists because a pr-agent that hangs *before* writing anything would
  otherwise block forever - the same hang, one phase earlier. Its default is deliberately an hour: it is a
  backstop against a hang, not a performance target, and a timeout that cut off a slow but valid review
  would be the silent-truncation failure this project avoids everywhere else.
- **A stopped hang is not a failed review - but only if it produced one.** When this code stops a process
  that had already written its artifacts, the killed status (143/137) is normalised to success and the
  sidecar is still recorded, because `preflight-gate` grades the artifact and propagating the status would
  turn a cosmetic exit problem into a blocked commit. A run stopped *without* an artifact keeps its
  non-zero status, so a caller's loop cannot read a missing review as a pass. Any status other than this
  code's own TERM/KILL is propagated unchanged, so a genuine pr-agent failure is not swallowed either.

The behaviour is guarded offline by `REQ-HOOK-32`, which drives fake `pr-agent` scripts - the review
cannot be reproduced in CI (no key, no network), and "the artifact is fine, the process is not" is
precisely the shape being guarded. It runs the helper under its own watchdog, because a regression here
hangs rather than fails and a test that stalls the suite reports nothing.

See `docs/runbooks/troubleshooting.md` for the measured symptoms, what is and is not known about the cause, and the
reasoning-budget lever that correlates with it.

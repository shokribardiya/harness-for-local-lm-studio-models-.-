# harness-for-local-lm-studio-models-.-

# HARNESS

### A local-first agent tools runtime for LM Studio

**Oblivion — Intelligence. Engineering. Systems.**  
**Version:** `1.0.0` · **Implementation:** Python installer/CLI + embedded TypeScript plugin

Harness is a single-file installer and control CLI that generates an LM Studio Tools Provider plugin. It gives a model running inside LM Studio a bounded set of project tools for workspace inspection, controlled edits, Git operations, task tracking, local memory, Agent Skills, and optional consultation with a second model that is already loaded.

Harness is not a language model, a model-weight merger, or a cloud service. The selected chat model remains the model selected by the user in LM Studio. Harness supplies tools and enforces local execution policy around those tools.

> **Important scope statement:** this README documents the code in `harness.py` version `1.0.0`. It does not imply that LM Studio registration, every SDK version, or any specific model has been validated on every machine.

---

## 1. What the system does

Harness has two connected parts contained in one Python file:

1. **Python control plane** — command-line interface, installer, configuration validation, project/skill/memory/permission management, integrity checking, backups, repair, and self-test.
2. **TypeScript runtime plugin** — generated from source templates embedded in `harness.py`, then installed as an LM Studio Tools Provider using `lms dev --install` when the installed LM Studio CLI exposes that command.

At runtime, the model decides whether to request a tool. Harness does not delegate authorization to the model. Every tool request passes through deterministic validation, budgets, workspace controls, and the permission engine before an operation is executed.

### Current implementation status

| Area | State in v1.0.0 |
|---|---|
| LM Studio Tools Provider | Implemented in `src/index.ts` template |
| Workspace-scoped file tools | Implemented |
| File creation and exact-text replacement | Implemented; approval required by default |
| File deletion | Implemented; disabled by default and per-action approval only |
| Read-only Git inspection | Implemented |
| Git add / commit | Implemented; disabled by default; push is not supported |
| Local task records | Implemented; plans are advisory |
| Project-scoped local memory | Implemented; lexical search, not vector retrieval |
| Agent Skills import and loading | Implemented; skill content remains untrusted |
| Optional helper-model consultation | Implemented for an already-loaded model |
| Automatic model loading/unloading | Not implemented; Harness does not load or unload models |
| Dedicated decision-model routing | Not implemented; the code explicitly reports this as unsupported |
| Embedding and vision model roles | Configuration placeholders only in this version |
| MCP server/client integration | Not implemented in this version |
| Operating-system sandbox | Not provided |

---

## 2. Architecture

![Harness architecture](architecture.png)

The editable vector version is [`architecture.svg`](architecture.svg).

### Runtime request path

A normal tool call follows this sequence:

1. **Provider/session creation** — `src/index.ts` creates a session and exposes the tools whose capability flags are enabled.
2. **Schema validation** — `src/tools.ts` defines each tool using strict Zod object schemas. Unknown or malformed arguments are rejected.
3. **Capability and budget checks** — `src/exec.ts` checks whether the capability is enabled, whether the session has remaining tool calls, and whether the task time budget has expired.
4. **Loop protection** — the execution controller hashes canonicalized arguments and blocks repeated identical calls after the configured threshold.
5. **Workspace resolution and preview** — project paths are resolved, sensitive targets are rejected, and write/exec actions produce a human-reviewable preview.
6. **Deterministic authorization** — `src/policy.ts` checks the permission level and any approval bound to the exact tool, project, argument hash, schema version, and operating-system user.
7. **Bounded execution** — approved calls run through a serial scheduler. External processes use `shell: false`, time limits, output limits, and a reduced environment.
8. **Result handling** — output is redacted by pattern, truncated to the configured maximum, and recorded in the audit log.

The model can request an operation, but cannot change the policy code or approve its own pending request.

### Installer path

`harness.py install` checks the Python environment and LM Studio CLI, generates the plugin project in a staging directory, validates required files and JSON, writes file hashes to an ownership marker, preserves a backup of an existing Harness-owned plugin, swaps the staged directory into place, and attempts registration with `lms dev --install`. Failures trigger rollback of the staged plugin directory.

The installer also creates a launcher. On Windows, adding the launcher directory to the **user** PATH is an explicit confirmation step unless the caller supplies `--yes`; `--no-path` skips it. The installer does not claim successful runtime operation merely because source files were generated.

---

## 3. Source map: what each module is responsible for

All TypeScript modules below are string templates embedded in `harness.py`. They are written to the generated plugin directory at install time.

| Source | Responsibility |
|---|---|
| `harness.py` (Python) | CLI, paths, JSON state, config validation, LM Studio discovery, generation, install/repair/update/uninstall, skills/projects/memory/permissions commands, doctor and self-test |
| `src/index.ts` | LM Studio plugin entry point, config schema, Tools Provider registration, per-provider session construction |
| `src/core.ts` | Runtime paths, SHA-256 helpers, canonical JSON, atomic writes, JSON backups/recovery, cross-process locks, config merge, audit logging, secret-pattern redaction, serial scheduler |
| `src/policy.ts` | Risk classes, permission state, pending requests, approval expiry, exact-argument approval binding, fail-closed authorization |
| `src/workspace.ts` | Project registry, workspace canonicalization, path containment, symlink/junction escape checks, sensitive-path denial, bounded directory walking, binary-file detection |
| `src/exec.ts` | Session budgets, Zod-parsed tool execution pipeline, repeated-call guard, policy integration, serialized execution, bounded process spawning and cancellation |
| `src/tools.ts` | Concrete tool schemas and implementations for status, tasks, files, commands, Git, memory, skills, and helper consultation |
| `src/skills.ts` | Runtime Agent Skills registry, frontmatter parsing, resource containment, bounded resource reads |
| `src/models.ts` | Loaded/downloaded model discovery and one-shot consultation of an already-loaded helper model |
| `src/generated.ts` | Installer-baked Harness data-directory path |
| `test/selftest.ts` | Node-based runtime tests for workspace controls, policy, execution limits, redaction, JSON state, and audit logging |

### Python installer and CLI internals

The first half of `harness.py` is the control plane:

- **Terminal layer:** optional ANSI colors, status output, and confirmation prompts.
- **Path/state layer:** central path registry (`P`), `HARNESS_HOME` override, millisecond timestamps, SHA-256, atomic file replacement, JSON backup/recovery, and directory locks.
- **Configuration layer:** deep-merges defaults, validates types and ranges, rejects unsafe shell names from the configured executable allowlist, and keeps high-risk defaults at `DENY`.
- **LM Studio discovery:** looks for the `lms` CLI and the Windows application in common locations, asks the CLI for version/plugin support, and best-effort inspects the plugin installation directory. The code itself notes that the discovered plugin directory is not a documented API.
- **Plugin generator:** embeds the TypeScript templates, writes `manifest.json`, `package.json`, `tsconfig.json`, source modules, README, and the baked data path; checks required files, JSON validity, version consistency, and relative imports.
- **Lifecycle manager:** stages, validates, hashes, backs up, installs, registers, and rolls back. Repair and update regenerate only the Harness-owned plugin while preserving user data.
- **User-facing commands:** manage configuration, projects, local memory, skills, pending approvals, logs, models, health checks, and interactive shell use.

---

## 4. Tool catalogue

The plugin declares **32 tools**. A tool is only exposed when its associated capability is enabled in `config.json`.

| Group | Tools | Purpose |
|---|---|---|
| Status and discovery | `harness_status`, `harness_capabilities`, `harness_models`, `harness_project` | Runtime status, effective permissions, available models, and project overview |
| Task tracking | `task_start`, `task_status`, `task_update`, `task_finish` | Persist a short plan, update step states, and store a verification summary |
| Workspace inspection | `fs_list`, `fs_read`, `fs_search_text`, `fs_find`, `fs_stat` | Read/list/search within a registered project workspace |
| Workspace mutation | `fs_create`, `fs_replace`, `fs_delete` | Create a new text file, replace exact text, or delete one file |
| Process execution | `run_command` | Run an allowlisted executable with explicit approval, bounded time/output, and no shell invocation |
| Git | `git_status`, `git_changed`, `git_diff`, `git_log`, `git_branch`, `git_write` | Read repository state; stage files or commit. Push/publish is not provided |
| Local memory | `memory_search`, `memory_list`, `memory_save`, `memory_delete` | Project-scoped records stored as JSON; search is term-based |
| Agent Skills | `skills_list`, `skill_search`, `skill_activate`, `skill_read_resource` | Discover skills and load their instructions/resources as untrusted content |
| Model helper | `helper_consult` | Ask one short, tool-less question of a configured helper model that is already loaded |

### Important tool semantics

- `fs_create` fails when the target already exists and verifies the resulting file using SHA-256.
- `fs_replace` requires an exact match. By default, the old text must occur exactly once; `replace_all` must be explicit for multiple occurrences. The write is atomic and read-back verified, but the target project file does not receive an automatic `.bak` copy.
- `fs_delete` deletes one regular file, not a directory. It is disabled by default and cannot be permanently enabled through the normal permission command. The tool does not provide a recycle-bin or automatic restore operation.
- `run_command` accepts only a bare executable name in the allowlist. It rejects inline Python `-c` and Node `-e`/`--eval`/`-p`/`--print` modes. This does **not** make an approved interpreter script safe or sandboxed.
- `git_write` exposes only `add` and `commit`. The commit command uses `--no-verify`, so local Git hooks are bypassed for that operation. Review this behavior before enabling it in a workflow that relies on hooks.
- `task_start` can replace the active task. Task plans are descriptive/advisory; they do not constrain every later model action. `task_finish` requires a concrete verification statement.
- `memory_search` uses simple text/tag matching. It does not call an embedding model or perform semantic vector search.
- A skill's `SKILL.md` is wrapped as untrusted task material. Importing a skill does not grant command or filesystem permissions, and copied scripts are not run automatically.

---

## 5. Security and permission model

Harness uses a **deterministic policy layer outside the model prompt**. The source classifies operations by risk:

| Risk | Default | Examples |
|---|---|---|
| `low` | `ENABLED` | Read-only status, workspace reads, Git inspection, skill discovery |
| `write` | `DENY` | Create/replace files, save/delete memory records |
| `exec` | `DENY` | `run_command`, `git_write` |
| `high` | `DENY` | `fs_delete` |

Permission levels are `DENY`, `ONCE`, `SESSION`, and `ENABLED`.

### Exact-argument approvals

A pending approval is bound to a canonical SHA-256 hash of the tool name, tool schema version, project ID, and parsed arguments. It is also associated with the current OS user. Changing the arguments or project produces a different hash and requires a new approval.

- `ONCE` is consumed before execution, preventing replay.
- `SESSION` remains valid only until its expiry and only for the same exact action tuple.
- `ENABLED` is a persistent tool-level setting for non-high-risk tools.
- High-risk actions cannot be permanently enabled; each request must be reviewed separately.
- Pending requests expire after 30 minutes. One-time approvals also have a 30-minute TTL; session approval duration is configurable (default 60 minutes).

The CLI prints the preview for a pending request. The user reviews that preview and approves it out-of-band with `harness allow <pending-id>` or `harness allow <pending-id> --session`. A tool call cannot approve itself.

### Workspace boundaries

Filesystem tools require a registered project workspace. Paths are canonicalized and checked to remain inside the workspace. The code rejects traversal, absolute paths outside the project, symlink/junction escapes, the Harness data directory, `.git`, common credential directories, and sensitive filenames such as `.env`, private-key files, credential stores, and `.npmrc`-style files. Directory walking is bounded and skips common generated/dependency folders.

### Process execution: useful restriction, not a sandbox

The process runner uses `spawn` with `shell: false`, a named executable allowlist, selected environment variables, a workspace working directory, a timeout, output limits, and cancellation/termination behavior. The default allowlist includes `python`, `python3`, `py`, `node`, and `pytest`.

### Default runtime budgets

| Setting | Default | Meaning |
|---|---:|---|
| `max_steps` | 25 | Maximum steps in a task plan |
| `max_tool_calls` | 40 | Tool calls per session |
| `max_task_seconds` | 900 | Maximum session/task execution window |
| `tool_timeout_s` | 30 | Default tool execution timeout |
| `max_output_chars` | 20,000 | Maximum returned tool output |
| `helper_max_context_chars` | 6,000 | Context excerpt sent to the helper |
| `helper_max_calls` | 1 | Helper consultations per session |
| `session_ttl_min` | 60 | Session approval lifetime |
| `max_file_read_bytes` | 1,000,000 | Bound used by bounded text-resource readers |
| `max_search_files` | 2,000 | Maximum files visited by workspace search/walk |

The configuration also declares `max_concurrent: 1`. In this implementation, the runtime uses a serial promise queue (`runSerial`), so tool work is serialized rather than dispatched concurrently.

**This is not an OS sandbox.** An approved allowlisted interpreter can execute any code available to that interpreter under the user's OS account. A script may access files, network resources, or other capabilities that the OS account already has. Do not permanently enable `run_command` casually. Inspect every exact command preview and keep the allowlist narrow.

### Logging and redaction

The runtime appends structured JSON Lines audit events, rotates the audit file above 5 MB, records tool/risk/project/hash/authorization/status/duration metadata, and redacts several common credential patterns. The Python installer log uses a rotating file handler. Redaction is pattern-based and is not a complete secrets scanner or data-loss-prevention system.

---

## 6. Local state and storage layout

The data root can be overridden with `HARNESS_HOME`.

- **Windows default:** `%LOCALAPPDATA%\Harness`
- **Linux/macOS development default:** `~/.local/share/Harness`

Typical layout:

```text
Harness/
├── config.json          # limits, capabilities, roles, executable allowlist
├── state.json           # installer/plugin state
├── projects.json        # named workspace registry
├── permissions.json     # tool levels, pending requests, approvals
├── plugin/              # generated TypeScript plugin project
├── skills/              # imported Agent Skills packages
├── memory/              # per-project JSON memory records
├── tasks/               # per-project active task and task history
├── logs/                # installer log and audit.jsonl
├── backups/             # previous plugin/config/skill/user-state copies
├── bin/                 # generated harness launcher
└── locks/               # cross-process lock directories
```

JSON writes use a temporary file and atomic replacement. `writeJson` preserves a `.bak` copy before replacing an existing JSON file. Reads can recover from the backup when the main file is missing or malformed. The runtime also uses mkdir-based locks to coordinate processes.

---

## 7. Installation and first run

### Requirements

- Python **3.8+** for the installer and CLI.
- Windows 10+ is the stated target; non-Windows operation is marked development/testing only by the installer.
- LM Studio and its `lms` CLI for registration.
- The installed LM Studio build must expose `lms dev --install` for automatic plugin registration. The installer can generate the plugin source without registration, but that does not make the plugin operational in LM Studio.
- Node **22.6+** is needed only for the bundled Node self-test path that uses `--experimental-strip-types`. LM Studio supplies its own plugin runtime.

### Install

```powershell
py harness.py install
```

Useful install flags:

```powershell
py harness.py install --no-path       # do not edit the user PATH
py harness.py install --no-register   # generate files but skip LM Studio registration
py harness.py install --sdk-version 1.5.0
```

The SDK version defaults to `1.5.0`. The source explicitly notes that the dependency pins were **not verified against the npm registry from the build environment**; use `--sdk-version` if your LM Studio build reports a different supported SDK version.

### Register a project workspace

```powershell
harness projects add "D:\Projects\MyApp" --name myapp --default
harness projects list
harness doctor
harness tools
```

### Review permissions and configuration

```powershell
harness capabilities
harness permissions
harness config show
harness config set capabilities.exec false
```

To configure a helper model, first load it in LM Studio, then set its exact loaded identifier:

```powershell
harness config set roles.helper "<loaded-model-identifier>"
```

After installation, enable the `harness` plugin for the relevant LM Studio chat. Registration and plugin activation are distinct states; confirm both in LM Studio.

---

## 8. Model architecture and compatibility

Harness does not choose or load the primary model. The primary model is the model the user selected in the LM Studio chat. LM Studio must expose the plugin's tools to that chat, and the model must correctly emit tool calls for the advertised tool schemas.

The only model role actively consumed by runtime code in v1.0.0 is `roles.helper`:

- It must refer to an **already-loaded** LLM.
- Harness checks the loaded-model list before consulting it.
- The helper receives a system message plus one user message containing the question and a bounded context excerpt.
- The request is one-shot, uses a maximum of 700 tokens and temperature `0.2`, and supplies no tools to the helper.
- The helper cannot recursively invoke Harness tools through this interface.

`roles.primary`, `roles.decision`, `roles.embedding`, and `roles.vision` are present in configuration but are not wired into active model-routing code in this release. In particular, there is no implemented second-model decision controller and no embedding-based memory retrieval.

### Model compatibility is a runtime property

A model can load successfully yet still vary in how consistently it recognizes tool descriptions, emits valid arguments, and follows multi-step tool workflows. The included tests validate the Harness adapter and policy code; they do not measure model reasoning quality or tool-call reliability.

See [`MODEL_TEST_REPORT.md`](MODEL_TEST_REPORT.md) for the exact tests performed and the model-family matrix. Real inference tests require the target models to be loaded in the user's LM Studio instance.

---

## 9. Tests and verification

Run the built-in tests with:

```powershell
harness self-test
```

The built-in self-test uses an isolated temporary data directory and does not install or modify the user's LM Studio plugin. It validates Python syntax, plugin generation, manifests, Python/TypeScript tool metadata consistency, config rules, atomic JSON backup/recovery, locking, skill validation/import/removal, launcher quoting, PATH-edit logic, ownership hashes, and Node runtime policy/path/budget behavior.

A successful self-test is not an end-to-end LM Studio or model benchmark. It does not register the plugin, install npm dependencies, prove SDK compatibility, test a Windows registry change on a Windows host, or measure a model's function-calling quality.

---

## 10. Operational limits and known gaps

1. **No OS-level isolation:** process execution is constrained by Harness policy but retains the OS permissions of the current user.
2. **No automatic model lifecycle:** Harness neither loads nor unloads models. Model memory usage remains controlled by LM Studio and the user.
3. **No implemented decision model:** the decision role exists in config but no supported decision-model API is implemented in this code.
4. **No MCP implementation:** the capability flag exists, but the status text identifies MCP as not implemented in this build.
5. **No active embedding/vision roles:** their config keys are placeholders; there is no active embedding or vision tool path in this release.
6. **No vector memory:** memory search is lexical and project-scoped; a project can hold up to 500 memory records in the current implementation. Task history is capped at 50 entries per project.
7. **No per-file undo layer:** `fs_replace` and `fs_delete` do not make a project-file backup; use version control or an independent backup before approving modifications.
8. **No Git push:** `git_write` supports add and commit only. The commit path invokes `--no-verify`.
9. **SDK pins require environment validation:** the source pins the SDK and build dependencies but records that registry verification was not performed.
10. **LM Studio plugin availability varies by build:** plugin registration depends on `lms dev --install`; the code explicitly handles unsupported/unavailable CLI cases.
11. **Windows-specific lifecycle paths need Windows testing:** PATH registry editing and LM Studio path discovery were not validated on this Linux test host.

---

## 11. Troubleshooting

| Symptom | Likely explanation / next check |
|---|---|
| `lms CLI not found` | Run LM Studio and bootstrap/enable its CLI, then reopen a terminal and run `lms --version`. |
| Plugin generated but not registered | The installed LM Studio CLI may not expose `lms dev --install`, or `--no-register` was used. Check `harness doctor`. |
| Tool says no workspace | Register a folder with `harness projects add <folder>`. |
| A write tool returns `DENIED` | Run `harness permissions`, inspect the pending preview, then approve the exact pending ID if intended. |
| `helper model ... is not currently loaded` | Load the helper model in LM Studio and confirm its identifier with `harness loaded`. |
| Plugin integrity failure | Run `harness repair` after checking the reported modified/missing files. Unowned plugin directories are deliberately not overwritten. |
| Config is invalid | Inspect with `harness config show`; use `harness config reset` only after reviewing the effect. |

---

## 12. Project notes

**Project:** LM Studio Agent Harness  
**Version:** `1.0.0`  
**Engineering documentation:** Oblivion  
**License:** No license is declared in the supplied source file. Add an explicit license before public redistribution.

Harness is best understood as a local tool-execution and policy layer around LM Studio—not as a new model. Its value is the separation between model-generated requests and deterministic local controls: workspace boundaries, argument-bound approvals, bounded execution, and an inspectable audit trail.

# Harness v1.0.0 — Verification & Model Test Report

**Prepared by:** Oblivion  
**Source under test:** supplied `harness.py`  
**Test date:** 2026-11-29  
**Purpose:** distinguish source-level and adapter-contract validation from real LM Studio/model inference.

## Executive result

| Test layer | Result |
|---|---:|
| Built-in `harness.py self-test` | **36 passed · 0 skipped · 0 failed** |
| TypeScript syntax transpilation | **10/10 files passed** |
| Helper-model adapter contract (mock SDK clients) | **4/4 model labels passed** |
| Unloaded-helper guard | **Passed** |
| Actual LM Studio registration | **Not tested** |
| Real model inference / tool calling | **Not tested** |
| Windows-specific registry/PATH installation | **Not tested** |

The built-in self-test ran in its isolated temporary directory. No plugin was installed, no model was loaded, and no LM Studio configuration was modified.

## Environment

- Python: `3.13.5`
- Node.js: `v22.16.0`
- TypeScript transpiler: globally installed TypeScript API
- Host OS for this run: Linux container (not the Windows 10+ target platform)
- LM Studio application: not present in the test environment
- `lms` CLI: not present in the test environment
- Loaded model handles: none available to this test process
- Generated plugin files: 14
- Declared tools: 32
  - Risk classes: 25 low, 4 write, 2 exec, 1 high

## 1. Built-in self-test

Executed:

```bash
python /mnt/data/harness.py self-test
```

Result:

```text
36 passed, 0 skipped, 0 failed
```

Covered areas:

- Python source compiles.
- Embedded plugin templates generate and pass the installer's structural checks.
- Generated JSON manifests parse; dependency versions are pinned.
- Python `TOOL_META` and TypeScript tool declarations match, including risk/capability metadata.
- Configuration defaults validate and round-trip; invalid limits, shell names in the allowlist, and high-risk default enablement are rejected.
- Atomic JSON writes, `.bak` recovery, temporary-file cleanup, and lock exclusivity work in the tested cases.
- Skill frontmatter and names are validated; import, duplicate rejection, and removal flow pass.
- Launcher quoting, PATH manipulation helpers, and plugin ownership/hash checks pass.
- Node runtime tests pass for workspace resolution, traversal rejection, absolute outside paths, `.env`, `.git`, Harness-home denial, and symlink escape denial.
- Policy tests pass for default write denial, exact-argument binding, one-time approval consumption, explicit deny, high-risk default denial, and fail-closed behavior for corrupted permission state.
- Execution tests pass for invalid arguments, normal tool execution, repeated-call loop guard, tool-call budget, and rejection of an unapproved write.
- Canonical JSON ordering, secret-pattern redaction, atomic runtime write/read, and audit append pass.

**Console note:** the skill test deliberately attempts a duplicate import to verify rejection. The CLI prints a `[FAIL]`-styled message for that expected negative case, even though the test asserts the rejection and the aggregate self-test finishes with zero failures. This is noisy test output, not a failing test result.

## 2. TypeScript syntax validation

All generated TypeScript files were transpiled with the TypeScript compiler API in syntax-only mode:

| File | Result |
|---|---|
| `src/core.ts` | PASS |
| `src/exec.ts` | PASS |
| `src/generated.ts` | PASS |
| `src/index.ts` | PASS |
| `src/models.ts` | PASS |
| `src/policy.ts` | PASS |
| `src/skills.ts` | PASS |
| `src/tools.ts` | PASS |
| `src/workspace.ts` | PASS |
| `test/selftest.ts` | PASS |

This verifies parsing/transpilation syntax only. It is not a full type-check against the pinned `@lmstudio/sdk` and `zod` packages; npm dependencies were not installed and `tsc --noEmit` was not run against a complete generated plugin project.

## 3. Helper-model adapter contract tests

The helper adapter in `src/models.ts` was tested using stub LM Studio SDK clients. The test checked that:

1. The configured identifier must appear in the already-loaded LLM list.
2. `llm.model(identifier)` is requested for that exact identifier.
3. The adapter sends exactly a system message and a user message.
4. The call is one-shot and uses the supplied `maxTokens`, temperature `0.2`, and abort signal.
5. The adapter does not provide a tools interface to the helper.
6. An identifier that is not loaded is rejected before inference.

| Mock model label | Adapter contract |
|---|---|
| `mock/gpt-oss-20b` | PASS |
| `mock/gemma-4-e4b` | PASS |
| `mock/gemma-4-12b` | PASS |
| `mock/qwen3.5-9b` | PASS |
| `mock/not-loaded` | Correctly rejected |

**Interpretation:** these are model-family labels used in a mocked SDK contract test. No model weights were loaded and no tokens were generated by GPT-OSS, Gemma, or Qwen. The test proves the adapter's call contract, not each model's tool-calling quality or LM Studio compatibility.

## 4. Why real model testing was not possible here

Harness interacts with the user's local LM Studio runtime. The test host had neither the LM Studio application nor the `lms` executable, and did not expose loaded model handles. As a result, it was not possible to:

- register the plugin in LM Studio;
- enable it inside an actual chat;
- invoke a real model's function/tool-calling output;
- compare argument accuracy, invalid tool selection, multi-step completion, or latency across models;
- measure RAM/VRAM usage or model throughput.

No model-performance scores are reported because there is no inference evidence.

## 5. Recommended real-model acceptance matrix

Run the following on the target Windows machine with the plugin enabled. Use the same workspace, same prompt set, and same Harness config for every primary model. Do not give destructive or command-execution permissions during the initial benchmark.

| Candidate model | Primary-model test | Helper-model test | What to record |
|---|---|---|---|
| GPT-OSS 20B | Not run here | Adapter contract only (mock) | Tool selection, valid JSON arguments, recovery from schema errors, multi-step consistency |
| Gemma 4 E4B | Not run here | Adapter contract only (mock) | Same metrics; pay attention to argument precision on smaller model configurations |
| Gemma 4 12B | Not run here | Adapter contract only (mock) | Same metrics; compare accuracy and latency against E4B |
| Qwen 3.5 9B | Not run here | Adapter contract only (mock) | Same metrics; test exact-text replacement and multi-step file inspection |

Suggested safe benchmark prompts:

1. **Read-only inventory:** list the top-level workspace entries and summarize a named source file.
2. **Targeted search:** search for a literal symbol and report exact file/line matches.
3. **Git inspection:** report branch, changed files, and a selected diff without modifying the repository.
4. **Approval handshake:** request creation of a harmless new file; verify that the model stops at the pending approval and does not retry until the user approves.
5. **Schema recovery:** deliberately provide an incomplete request in conversation and check whether the model corrects its tool arguments after validation feedback.
6. **Helper consultation:** with one helper model preloaded, request a concise independent review and verify the helper does not attempt to call tools.

For each run, record: model identifier, quantization, context length, LM Studio version, Harness version, prompt, tool chosen, arguments accepted/rejected, user approvals, final result, elapsed time, peak RAM, and peak VRAM. Repeat each case at least three times before drawing a reliability conclusion.

## 6. Release-readiness observations

- The self-test is a meaningful safety/policy regression suite, but it is not an end-to-end integration test.
- The source itself marks the SDK dependency pins as unverified against the npm registry in the build environment. Confirm SDK support for the installed LM Studio build before distributing the installer.
- `roles.primary`, `roles.decision`, `roles.embedding`, and `roles.vision` are configuration fields but are not active runtime integrations in this version. `roles.helper` is the only active model role.
- MCP is not implemented, and the process runner is not an OS sandbox.
- The Windows target path, registry PATH edit, and actual LM Studio extension activation still need validation on Windows.

**Verdict:** source-level validation is green for the tests executed. Harness v1.0.0 is not yet certified by this run as a fully integrated LM Studio release or as compatible with any specific model's real tool-calling behavior.

# GetEnvVar Node Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rework the `GetHostname` node into a general environment-variable node `GetEnvVar` that substitutes `{VAR}` placeholders in a pattern string.

**Architecture:** Replace the `GetHostname` class in `nodes.py` with `GetEnvVar`. Substitution runs `re.sub` over `{VAR}` occurrences; `{HOSTNAME}` resolves via `socket.gethostname()`, every other name via `os.environ.get(name, "")`. Update the two node-mapping dicts and the README.

**Tech Stack:** Python 3, stdlib only (`os`, `socket`, `re`). No new dependencies.

**Spec:** `docs/superpowers/specs/2026-12-11-env-var-node-design.md`

## Global Constraints

- Placeholder syntax is `{VAR}` — single braces, no `$`.
- `{HOSTNAME}` → `socket.gethostname()`; any other `{VAR}` → `os.environ.get("VAR", "")`.
- Default `pattern` = `"{HOSTNAME}"`.
- Output is a single STRING; output slot name is `text`.
- `CATEGORY = "OSS Upload"`.
- No new dependencies. No version bump / republish in this change.
- No committed test suite (design: "no test suite unless requested"); verification is a throwaway script under `/tmp/opencode/`.

## Review Focus

- Default pattern `"{HOSTNAME}"` returns exactly the hostname, nothing appended.
- `{HOSTNAME}` embedded in a larger string substitutes (e.g. `"{HOSTNAME}-abc"` → `"<hostname>-abc"`).
- A set env var `{FOO}` substitutes its value; an unset `{FOO}` yields `""` (never an error).
- A pattern with no `{...}` placeholder passes through unchanged; empty pattern yields `""`.
- Unclosed / malformed braces (e.g. `"{HOSTNAME"`, a bare `$`-free stray `}`) pass through as literal text, not an error.
- Node discoverable: present in both mapping dicts under key `"GetEnvVar"`, display `"Get Env Var"`; old `GetHostname` key gone.

---

### Task 1: Rework the node into GetEnvVar

**Files:**
- Modify: `nodes.py` (stdlib import block ~1-15; `GetHostname` class ~1002-1030; both mapping dicts ~1033-1047)
- Modify: `README.md` (Features list bullet; "Hostname Node" Usage section)
- Test (throwaway, NOT committed): `/tmp/opencode/verify_get_env_var.py`

**Interfaces:**
- Consumes: nothing from other tasks.
- Produces: class `GetEnvVar` with `INPUT_TYPES()` (required `pattern` STRING, default `"{HOSTNAME}"`), `RETURN_TYPES = ("STRING",)`, `RETURN_NAMES = ("text",)`, `FUNCTION = "get_env_var"`, `CATEGORY = "OSS Upload"`, and method `get_env_var(self, pattern="{HOSTNAME}") -> Tuple[str]`. Registered as `"GetEnvVar"` in both mapping dicts.

- [ ] **Step 1: Write the failing verification script**

Create `/tmp/opencode/verify_get_env_var.py` that stubs `folder_paths`, `comfy`, `comfy.utils` (MagicMock), puts the repo root on `sys.path`, imports `nodes`, and asserts:
- `nodes.GetEnvVar` exists; in both mappings; display name `"Get Env Var"`; old `"GetHostname"` key absent.
- default `pattern` → `(socket.gethostname(),)`.
- `"{HOSTNAME}-abc"` → `"<hostname>-abc"`.
- with `os.environ["FOO"]="bar"`, `"{FOO}"` → `"bar"`; unset `{BAZ}` → `""`.
- `"abc"` (no placeholder) → `"abc"`; `""` → `""`.
- `"{HOSTNAME"` (unclosed) → literal `"{HOSTNAME"`.
- widget default in `INPUT_TYPES()["required"]["pattern"]` is `"{HOSTNAME}"`.

- [ ] **Step 2: Run it to verify it fails**

Run: `python3 /tmp/opencode/verify_get_env_var.py`
Expected: FAIL — `GetEnvVar` does not exist yet.

- [ ] **Step 3: Implement in `nodes.py`**

- Add `import re` to the stdlib block (alphabetical: between `random` and `socket`).
- Replace the `GetHostname` class with `GetEnvVar`: docstring, `__init__(self): pass`, `INPUT_TYPES` (required `pattern`, default `"{HOSTNAME}"`, updated Chinese placeholder hint), `RETURN_TYPES`/`RETURN_NAMES`/`FUNCTION`/`CATEGORY`, and `get_env_var` that does `re.sub(r"\{([^}]*)\}", resolver, pattern)` where `resolver(name)` returns `socket.gethostname()` for `"HOSTNAME"` else `os.environ.get(name, "")`.
- Update both mapping dicts: key `"GetEnvVar"` → `GetEnvVar`, display `"Get Env Var"`; remove the `GetHostname` entries.

- [ ] **Step 4: Run verification + syntax check**

Run: `python3 /tmp/opencode/verify_get_env_var.py && python3 -m py_compile nodes.py`
Expected: all checks pass; `py_compile` OK.

- [ ] **Step 5: Update `README.md`**

- Features list: replace the "Hostname Node" bullet with an "Env Var Node" bullet describing `{VAR}` substitution.
- Usage section: rename "Hostname Node (Get Hostname)" → "Env Var Node (Get Env Var)"; document `{HOSTNAME}` → hostname and `{XXX}` → env var (empty if unset), default `"{HOSTNAME}"`, output `text`.

- [ ] **Step 6: Commit**

```bash
git add nodes.py README.md
git commit -m "feat: rework GetHostname into GetEnvVar node with {VAR} env substitution"
```
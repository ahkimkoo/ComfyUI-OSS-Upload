# Env Var Node (GetEnvVar) — Design

Date: 2026-12-11 · Size: small change · Status: draft (pending approval)

## Intent

Rework the `GetHostname` node (published as v2.3.0) into a general
environment-variable node. It takes a `pattern` string with `{VAR}`
placeholders and returns the string with every placeholder substituted by an
environment variable — or by the machine hostname for `{HOSTNAME}`. Lets a
workflow embed machine/deployment-specific values (hostname, env config) into
strings such as OSS paths/filenames without an external node.

## Goals

- Replace class `GetHostname` with `GetEnvVar`, display name `"Get Env Var"`,
  registered in `NODE_CLASS_MAPPINGS` / `NODE_DISPLAY_NAME_MAPPINGS` in `nodes.py`.
- Single input `pattern` (STRING, default `"{HOSTNAME}"`); every `{VAR}`
  placeholder is substituted:
  - `{HOSTNAME}` → `socket.gethostname()` (special-cased).
  - any other `{VAR}` → `os.environ.get("VAR", "")` (empty string if unset).
- Single STRING output.
- Standard library only (`os`, `socket`, `re`); no new dependencies.

## Placeholder syntax (decided with the user)

- `{VAR}` — single braces, no `$`. Chosen over `${VAR}` so the already-published
  `{HOSTNAME}` format stays compatible.
- Multiple placeholders are all substituted.
- Unclosed / malformed braces (no matching `}`) are left as literal text.
- Single-pass: no nesting or recursive substitution.

## Non-goals

- No version bump / republish to Comfy Registry in this change (2.3.0 is
  immutable; republish is a separate step if wanted).
- No escaping mechanism for literal braces.
- No integration into the uploader nodes.

## Decisions (my call, overridable)

- `pattern` declared under `"required"` with a default (same as before): default
  `"{HOSTNAME}"` keeps the "leave it alone → just the hostname" behavior.
- `CATEGORY = "OSS Upload"` (unchanged).
- Output name changes from `"hostname"` to `"text"` (the node is no longer
  hostname-specific).
- Substitution via `re.sub(r"\{([^}]*)\}", resolver, pattern)`; adds `import re`.
  `resolver(name)` returns `socket.gethostname()` for `"HOSTNAME"`, else
  `os.environ.get(name, "")`. A callable replacement is used so env values are
  inserted literally (no backslash-escape processing).

## Backward compatibility

- Format: `{HOSTNAME}` keeps working (same syntax as the published node).
- Node identity: the `GetHostname` class/mapping is replaced by `GetEnvVar`;
  workflows referencing `GetHostname` by class name must re-add the node
  (accepted — published the same day, minimal impact).

## Verification

- `python3 -m py_compile nodes.py` for syntax.
- Standalone script stubbing `folder_paths` / `comfy` (ComfyUI core is not
  installed) to import the real `nodes` module and exercise `GetEnvVar`:
  default → hostname; `{HOSTNAME}-abc` → suffix; `{FOO}` with env set → value;
  `{FOO}` unset → empty; no-placeholder passthrough; empty pattern; unclosed
  brace left literal; registration in both mappings.
- The repo has no test infrastructure; no test suite is added unless requested.

## Left to the builder

- Update the README Features-list entry and the node's Usage section.
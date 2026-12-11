# Get Hostname Node — Design

Date: 2026-12-11 · Size: small change · Status: approved

## Intent

Add a standalone ComfyUI node that outputs the machine's hostname, with an
optional `pattern` string in which the placeholder `{HOSTNAME}` is replaced by
the real hostname. Lets a workflow embed the hostname into a string (e.g. as an
OSS path/filename prefix) without needing any external node.

## Goals

- New node class `GetHostname`, display name `"Get Hostname"`, registered in
  `NODE_CLASS_MAPPINGS` and `NODE_DISPLAY_NAME_MAPPINGS` in `nodes.py`.
- Single input `pattern` (STRING, default `"{HOSTNAME}"`); every occurrence of
  `{HOSTNAME}` is replaced with the hostname.
- Single STRING output.
- Standard library only (`socket.gethostname()`); no new dependencies.

## Non-goals (confirmed with the user)

- No other template variables — `{HOSTNAME}` only.
- No integration into the existing uploader nodes' `path` / `filename` fields.

## Decisions (my call, overridable)

- `pattern` is declared under `"required"` with a default, not the `"optional"`
  slot: this guarantees the node always produces output, and the default gives
  the "leave it alone → just the hostname" behavior. It also matches how every
  other STRING input in this repo is declared.
- `CATEGORY = "OSS Upload"` so all of this plugin's nodes stay together in the
  node menu.
- Output name = `"hostname"`.
- Substitution is a plain `pattern.replace("{HOSTNAME}", hostname)`. A pattern
  that contains no `{HOSTNAME}` is returned unchanged; an empty pattern yields
  an empty string.

## Verification

- `python3 -m py_compile nodes.py` for syntax.
- Standalone check of the substitution logic (`socket.gethostname()` +
  `str.replace`), since `folder_paths` / `comfy` (ComfyUI core) are not
  installed in this environment and `nodes.py` cannot be imported directly.
- The repo has no test infrastructure; no test suite is added unless requested.

## Left to the builder

- Add a short README section documenting the new node.
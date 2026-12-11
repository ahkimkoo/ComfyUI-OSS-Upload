# Get Hostname Node Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a standalone ComfyUI node `GetHostname` that outputs the machine hostname, with an optional `pattern` string where every `{HOSTNAME}` is replaced by the hostname.

**Architecture:** One new node class in the existing `nodes.py`, following the same class shape as the existing uploader nodes (`INPUT_TYPES` classmethod, `FUNCTION` attribute, tuple return). Registered in the two module-level mapping dicts. No new dependencies — hostname comes from stdlib `socket.gethostname()`.

**Tech Stack:** Python 3, ComfyUI custom-node API, stdlib `socket`.

**Spec:** `docs/superpowers/specs/2026-12-11-get-hostname-node-design.md`

## Global Constraints

- No new dependencies — hostname via stdlib `socket.gethostname()` only.
- Only the `{HOSTNAME}` placeholder; no other template variables.
- Follow existing `nodes.py` conventions: class shape, registration in `NODE_CLASS_MAPPINGS` + `NODE_DISPLAY_NAME_MAPPINGS`, `CATEGORY = "OSS Upload"`.
- Default pattern is exactly `"{HOSTNAME}"`.

## Review Focus

- Default pattern `"{HOSTNAME}"` must return exactly the hostname with nothing appended.
- `{HOSTNAME}` embedded in a larger string must be substituted (e.g. `"{HOSTNAME}-abc"` → `"<hostname>-abc"`).
- A pattern containing no `{HOSTNAME}` must pass through unchanged.
- An empty pattern must yield an empty string, not an error.
- The node must be discoverable by ComfyUI: present in both mapping dicts under key `"GetHostname"`, display name `"Get Hostname"`.

---

### Task 1: GetHostname node, registration, and README

**Files:**
- Modify: `nodes.py` — add `import socket` to the stdlib import block; add `GetHostname` class after `OSSFileUploader` (before `NODE_CLASS_MAPPINGS`); add one entry to each mapping dict.
- Modify: `README.md` — add a short section documenting the node.
- Verify (throwaway, not committed): `/tmp/opencode/verify_get_hostname.py`

**Interfaces:**
- Produces: class `GetHostname` with `FUNCTION = "get_hostname"`, method `get_hostname(self, pattern: str = "{HOSTNAME}") -> tuple[str, ...]` returning `(formatted_string,)`; mapping key `"GetHostname"` in `NODE_CLASS_MAPPINGS` (value `GetHostname`) and `NODE_DISPLAY_NAME_MAPPINGS` (value `"Get Hostname"`).

- [ ] **Step 1: Write the failing verification script**

Create `/tmp/opencode/verify_get_hostname.py` that stubs the ComfyUI-only modules, imports `nodes` from the repo root, and exercises the real node class:

```python
import socket
import sys
from unittest.mock import MagicMock

sys.modules.setdefault("folder_paths", MagicMock())
sys.modules.setdefault("comfy", MagicMock())
sys.modules.setdefault("comfy.utils", MagicMock())
sys.path.insert(0, "/home/user/project/ComfyUI-OSS-Upload")

import nodes

host = socket.gethostname()
node = nodes.GetHostname()
assert node.get_hostname("{HOSTNAME}") == (host,)
assert node.get_hostname("{HOSTNAME}-abc") == (host + "-abc",)
assert node.get_hostname("plain") == ("plain",)
assert node.get_hostname("") == ("",)
assert node.INPUT_TYPES()["required"]["pattern"][1]["default"] == "{HOSTNAME}"
assert nodes.NODE_CLASS_MAPPINGS["GetHostname"] is nodes.GetHostname
assert nodes.NODE_DISPLAY_NAME_MAPPINGS["GetHostname"] == "Get Hostname"
print("ALL CHECKS PASSED")
```

- [ ] **Step 2: Run it to verify it fails**

Run: `python3 /tmp/opencode/verify_get_hostname.py`
Expected: FAIL with `AttributeError: module 'nodes' has no attribute 'GetHostname'`.

- [ ] **Step 3: Implement the node in `nodes.py`**

1. Add `import socket` to the stdlib import block (keep alphabetical order: `os, random, socket, string, time, uuid`).
2. Add the class (docstring style matches existing nodes):

```python
class GetHostname:
    """ComfyUI node that outputs the machine hostname, optionally wrapped in a pattern."""

    def __init__(self):
        pass

    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "pattern": (
                    "STRING",
                    {
                        "default": "{HOSTNAME}",
                        "multiline": False,
                        "placeholder": "变量表达式，{HOSTNAME} 会被替换为主机名",
                    },
                ),
            },
        }

    RETURN_TYPES = ("STRING",)
    RETURN_NAMES = ("hostname",)
    FUNCTION = "get_hostname"
    CATEGORY = "OSS Upload"

    def get_hostname(self, pattern="{HOSTNAME}"):
        hostname = socket.gethostname()
        return (pattern.replace("{HOSTNAME}", hostname),)
```

3. Register in both dicts: `"GetHostname": GetHostname,` in `NODE_CLASS_MAPPINGS` and `"GetHostname": "Get Hostname",` in `NODE_DISPLAY_NAME_MAPPINGS`.

- [ ] **Step 4: Run the verification script to verify it passes**

Run: `python3 /tmp/opencode/verify_get_hostname.py`
Expected: `ALL CHECKS PASSED`

- [ ] **Step 5: Syntax check and README**

Run: `python3 -m py_compile nodes.py` — Expected: exit 0, no output.

Add a short README section (after the Video Upload Node usage section) documenting: node name, `pattern` input (STRING, default `"{HOSTNAME}"`, `{HOSTNAME}` placeholder replaced by hostname, example `"{HOSTNAME}-abc"`), and the `hostname` STRING output.

- [ ] **Step 6: Commit**

```bash
git add nodes.py README.md
git commit -m "feat: add GetHostname node with {HOSTNAME} pattern support"
```

(The design doc and this plan are committed separately beforehand: `git add docs && git commit -m "docs: add GetHostname design spec and implementation plan"`.)
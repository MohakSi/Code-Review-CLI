# Code Review CLI

> A complete engineering reference. Read this top to bottom and you should be able to run, understand, and extend every part of this project.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Repository Structure](#3-repository-structure)
4. [Quick Start](#4-quick-start)
5. [CLI Command Reference](#5-cli-command-reference)
6. [Configuration](#6-configuration)
7. [Core Module & Function Reference (Docstrings)](#7-core-module--function-reference-docstrings)
8. [Review Modes](#8-review-modes)
9. [The Gemini Integration ("API")](#9-the-gemini-integration-api)
10. [Error & Exit Code Reference](#10-error--exit-code-reference)
11. [Onboarding Guide for New Contributors](#11-onboarding-guide-for-new-contributors)
12. [Architecture Decision Records (ADRs)](#12-architecture-decision-records-adrs)
13. [Known Gaps, Gotchas & Roadmap](#13-known-gaps-gotchas--roadmap)

---

## 1. Project Overview

**Project name:** Code Review CLI

**What it does:** Code Review CLI is a terminal tool that sends your code to Google Gemini and prints an AI code review in your terminal. It can review a single file, a git diff, pasted text, or re-review a file every time you save it. It also generates a standalone, interactive HTML dependency graph of any Python codebase.

**Language/framework:** Python 3.10+ (uses the `X | None` union syntax). It is a command-line application built on [Typer](https://typer.tiangolo.com/), not a web service.

**Key dependencies:**

| Package | Role | Used in |
|---|---|---|
| `typer` | CLI framework — defines commands, arguments, options, exits | `main.py` |
| `rich` | Terminal rendering — panels, Markdown, colored prompts | `main.py` |
| `google-genai` | Official Google Gemini SDK — sends prompts to the model | `reviewer.py` |
| `python-dotenv` | Loads `GEMINI_API_KEY` from a local `.env` file | `reviewer.py` |
| `pyperclip` | Declared in `requirements.txt` but **currently unused** | — |

> Note: `requirements.txt` does **not** pin versions. Builds resolve to the latest compatible release at install time. See [ADR-003](#adr-003-do-not-pin-dependency-versions-current-state) for why this is flagged.

**Main entry point / usage pattern:** Everything runs through `main.py` as a Typer app. There is no installed console script.

```bash
python main.py <command> [arguments] [options]

# examples
python main.py file app.py --mode security
python main.py diff --staged
python main.py graph .
```

---

## 2. Architecture

This is a small, flat, single-process CLI. There are two independent feature paths that share nothing but the `main.py` entry point: the **review path** (talks to Gemini) and the **graph path** (parses Python locally and writes HTML).

```mermaid
flowchart TB
    User([User in terminal])

    subgraph mainpy["main.py — Typer CLI + Rich UI"]
        file["file"]
        diff["diff"]
        paste["paste"]
        watch["watch"]
        graph["graph"]
    end

    subgraph reviewerpy["reviewer.py — review engine"]
        MODES["MODES (prompt templates)"]
        get_client["get_client() singleton"]
        review_fn["review()"]
        review_diff_fn["review_diff()"]
    end

    subgraph graphpy["grapher.py + visualizer.py — graph engine"]
        build_graph["build_graph()"]
        parse_file["parse_file() (AST)"]
        generate_html["generate_html()"]
    end

    Gemini([Gemini 2.0 Flash API])
    Git([git subprocess])
    Browser([Browser — opens file:// HTML])

    User --> mainpy
    file --> review_fn
    paste --> review_fn
    watch --> review_fn
    diff --> Git --> review_diff_fn
    review_fn --> get_client --> Gemini
    review_diff_fn --> get_client
    MODES --> review_fn
    MODES --> review_diff_fn

    graph --> build_graph --> parse_file
    build_graph --> generate_html --> Browser
```

**Two data flows in one sentence each:**

- **Review:** input (file / stdin / git diff) → assemble a prompt from a `MODES` template (+ optional context) → `Gemini.generate_content()` → render the response as Markdown inside a Rich panel.
- **Graph:** scan a directory for `*.py` → parse each file's AST → infer internal import edges → embed the result as JSON in a self-contained HTML file → optionally open it in the browser.

**Design properties to know:**

- **Stateless.** No database, no cache, no persisted state between runs. The only outputs are terminal text and an HTML file.
- **Synchronous & single request.** One Gemini call per review. No streaming, retries, or batching.
- **Offline graph generation; online graph viewing.** `build_graph` and `generate_html` need no network. The generated HTML pulls D3.js and Google Fonts from CDNs, so *viewing* the graph needs internet.

---

## 3. Repository Structure

The whole project lives at the repo root — there are no source subdirectories.

```
Code-Review-CLI/
├── main.py             # CLI entry point: all commands, Rich UI, git + browser orchestration
├── reviewer.py         # Gemini client, review-mode prompts, review() / review_diff()
├── grapher.py          # AST scan of a codebase → dependency graph dict
├── visualizer.py       # Renders a graph dict into a self-contained D3 HTML file
├── requirements.txt    # Python dependencies (unpinned)
├── .env.example        # Template for the one required env var
├── .gitignore          # Ignores .env, venvs, *.html, logs/
├── README.md           # This file
└── LICENSE             # MIT
```

**Runtime artifacts (gitignored, never committed):**

- `.env` — your real `GEMINI_API_KEY`
- `codebase_graph.html` (or your `--output` name) — generated graph
- `__pycache__/`, `venv/`, etc.

---

## 4. Quick Start

```bash
# 1. (Recommended) create and activate a virtual environment
python -m venv venv
source venv/bin/activate          # macOS/Linux
# venv\Scripts\activate           # Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure your API key
cp .env.example .env              # then edit .env and paste your real key

# 4. Run it
python main.py file main.py --mode general
```

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey). Paste it into `.env`:

```
GEMINI_API_KEY=your_real_key_here
```

The `graph` command does **not** require an API key. Every other command does.

---

## 5. CLI Command Reference

Target reader: an engineer using the tool for the first time. All commands are invoked as `python main.py <command>`.

### `file` — review a single file

Reads a file from disk and reviews it.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `path` | positional `str` | Yes | — | Path to the file to review. |
| `--mode`, `-m` | `str` | No | *prompts you interactively* | `general`, `security`, `explain`, or `refactor`. |
| `--context`, `-c` | `str` | No | `""` | Free-text hint added to the prompt (e.g. `"FastAPI route handler"`). |

```bash
python main.py file app.py
python main.py file app.py --mode security
python main.py file main.py --mode refactor --context "This is a FastAPI route handler"
```

If `--mode` is omitted, the tool prints a menu and asks you to pick a mode interactively.

---

### `diff` — review a git diff

Runs `git diff` in the current directory and reviews the output. Defaults to `security` mode.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `--base`, `-b` | `str` | No | `HEAD` | Base ref to diff against (e.g. `main`). Ignored when `--staged` is set. |
| `--mode`, `-m` | `str` | No | `security` | Review mode. |
| `--staged` | flag | No | `False` | Review only staged changes (`git diff --cached`). |

```bash
python main.py diff
python main.py diff --staged
python main.py diff --base main
python main.py diff --mode general
```

> **Important:** the diff is truncated to the first **6000 characters** before being sent to Gemini. Large diffs are silently cut off. See [ADR-004](#adr-004-truncate-diffs-to-6000-characters).

---

### `paste` — review pasted code

Reads code from standard input (stdin) and reviews it. Useful for snippets that aren't in a file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `--mode`, `-m` | `str` | No | *prompts you interactively* | Review mode. |
| `--context`, `-c` | `str` | No | `""` | Extra context for the prompt. |

```bash
python main.py paste
# paste your code, then press Ctrl+D (macOS/Linux) or Ctrl+Z then Enter (Windows)
```

---

### `watch` — auto-review on save

Polls a file every 2 seconds and re-reviews it whenever its contents change (detected by MD5 hash). Defaults to `general` mode. Stop with `Ctrl+C`.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `path` | positional `str` | Yes | — | File to watch. |
| `--mode`, `-m` | `str` | No | `general` | Review mode. |

```bash
python main.py watch app.py
python main.py watch main.py --mode security
```

> Each save triggers a full Gemini call. Watching a file you edit frequently can consume API quota quickly.

---

### `graph` — generate a dependency graph

Scans a Python codebase, builds an internal import graph, writes a self-contained interactive HTML file, and opens it in your browser. **No API key needed.**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `path` | positional `str` | No | `.` | Root directory to scan. |
| `--output`, `-o` | `str` | No | `codebase_graph.html` | Output HTML path. |
| `--no-open` | flag | No | `False` | Generate the file but don't open the browser. |

```bash
python main.py graph .
python main.py graph /path/to/another/project
python main.py graph . --output mygraph.html
python main.py graph . --no-open
```

**In the rendered graph:** each `.py` file is a node sized by lines of code; orange nodes are hubs with many dependencies; purple nodes are regular modules. Click a node to see its classes and functions, search in the sidebar, scroll to zoom, drag to pan.

---

## 6. Configuration

There is no config file. Configuration is one environment variable plus a handful of in-code constants.

### Environment variables

| Variable | Required | Loaded by | Used by |
|---|---|---|---|
| `GEMINI_API_KEY` | Yes (for all review commands) | `load_dotenv()` in `reviewer.py` | `genai.Client(api_key=...)` |

The key is read from a local `.env` file (which is gitignored). Never commit a real key.

### In-code constants worth knowing

| Constant | File | Value | Meaning |
|---|---|---|---|
| `MODEL` | `reviewer.py` | `"gemini-2.0-flash"` | The Gemini model used for every call. |
| diff cap | `main.py` | `diff[:6000]` | Max characters of a diff sent to the model. |
| poll interval | `main.py` | `time.sleep(2)` | How often `watch` checks for file changes. |
| skip dirs | `grapher.py` | `{__pycache__, .venv, venv, env, .git, node_modules, migrations}` | Directories excluded from the graph scan. |
| function cap | `grapher.py` | `functions[:10]` | Max functions stored per node for display. |

---

## 7. Core Module & Function Reference (Docstrings)

This section documents the **contract** (what each function does, its inputs, outputs, raised exceptions, and non-obvious behavior) for the most important functions. These are ship-ready docstrings — the actual code does not yet carry all of them, so use this as the source of truth and copy into the source as you touch each function.

> **Note for security review (per repo rules):** `get_client()` reads a secret (`GEMINI_API_KEY`) from the environment via `python-dotenv` and never hardcodes it — this satisfies the "no hardcoded credentials" rule. When extending these functions, keep the key in the environment and never log it.

### `reviewer.py`

#### `get_client() -> genai.Client`

```python
def get_client() -> genai.Client:
    """Return a lazily-initialized, process-wide Gemini client.

    Creates a ``genai.Client`` on first call using ``GEMINI_API_KEY`` from the
    environment, caches it in the module-level ``_client`` global, and returns
    the same instance on every subsequent call.

    Returns:
        genai.Client: The shared Gemini client instance.

    Raises:
        Exceptions are not raised here for a missing key. ``genai.Client`` is
        constructed with ``api_key=None`` when ``GEMINI_API_KEY`` is unset; the
        failure surfaces later as an authentication error from ``google-genai``
        on the first ``generate_content`` call.

    Notes:
        - This is a deliberate singleton. The first caller's environment wins;
          changing ``GEMINI_API_KEY`` after the first call has no effect.
        - Not thread-safe. The lazy init has a check-then-set race; acceptable
          for a single-threaded CLI, but guard it before adding concurrency.

    Example:
        >>> client = get_client()
        >>> resp = client.models.generate_content(
        ...     model="gemini-2.0-flash", contents="ping"
        ... )
    """
```

#### `review(code: str, mode: str = "general", context: str = "") -> str`

```python
def review(code: str, mode: str = "general", context: str = "") -> str:
    """Run an AI code review over a block of source code.

    Selects a prompt template from ``MODES`` based on ``mode``, optionally
    prepends a context hint, sends the assembled prompt to Gemini, and returns
    the model's reply.

    Args:
        code: The source code to review. Sent verbatim inside a fenced block.
        mode: One of ``"general"``, ``"security"``, ``"explain"``, or
            ``"refactor"``. Unknown values silently fall back to ``"general"``.
        context: Optional free-text hint about the code (e.g. the framework or
            the file's role). Empty string means no context is added.

    Returns:
        str: The model's review text, stripped of leading/trailing whitespace.
        Markdown is expected and rendered by the caller.

    Raises:
        Propagates exceptions from ``google-genai`` (e.g. authentication,
        quota, or network errors). No retry or fallback is performed.

    Notes:
        - There is no input-size limit here; very large ``code`` may exceed the
          model's context window and fail at the API.
        - An invalid ``mode`` does NOT raise — it quietly degrades to general
          review. Validate upstream if strictness matters.

    Example:
        >>> review("def f(x): return x/0", mode="general")
        '1. BUGS — ... ZeroDivisionError ...'
        >>> review(src, mode="refactor", context="Django view")
        '...'
    """
```

#### `review_diff(diff: str, mode: str = "security") -> str`

```python
def review_diff(diff: str, mode: str = "security") -> str:
    """Run an AI code review focused on a git diff.

    Like ``review``, but wraps the input in diff-aware framing that tells the
    model that ``+`` lines are additions and ``-`` lines are removals, and asks
    it to focus on what changed. Defaults to security mode.

    Args:
        diff: Unified-diff text (typically the output of ``git diff``).
        mode: Review mode. Unknown values fall back to ``"security"``.

    Returns:
        str: The model's review text, whitespace-stripped.

    Raises:
        Propagates ``google-genai`` exceptions. No retry or fallback.

    Notes:
        - The CLI truncates the diff to 6000 characters before calling this,
          but this function itself imposes no length limit.
        - Fallback mode here is ``"security"``, not ``"general"`` as in
          ``review`` — chosen because diffs are most often reviewed for risk.

    Example:
        >>> diff = subprocess.check_output(["git", "diff", "HEAD"]).decode()
        >>> review_diff(diff)
        'Security risk: MEDIUM ...'
    """
```

### `grapher.py`

#### `class FileNode`

```python
@dataclass
class FileNode:
    """In-memory representation of one parsed Python file.

    Attributes:
        path: File path relative to the scan root (e.g. ``"pkg/mod.py"``).
        module: Dotted module name derived from ``path`` (e.g. ``"pkg.mod"``).
        classes: Names of top-level and nested classes found via AST.
        functions: Names of functions found via AST (sync and async).
        imports: Raw imported module names (both ``import x`` and
            ``from y import z`` contribute the module portion).
        loc: Lines of code, counted as ``len(source.splitlines())``.
    """
```

#### `parse_file(path: Path, root: Path) -> FileNode | None`

```python
def parse_file(path: Path, root: Path) -> FileNode | None:
    """Parse a single Python file into a ``FileNode``.

    Reads the file, parses its AST, and extracts class names, function names
    (sync + async), and imported module names.

    Args:
        path: Absolute or relative path to the ``.py`` file.
        root: Scan root, used to compute the relative path and module name.

    Returns:
        FileNode | None: A populated node on success, or ``None`` if the file
        cannot be read or contains invalid Python.

    Notes:
        - Returns ``None`` (never raises) on read errors or ``SyntaxError`` so
          the overall scan can skip bad files and continue.
        - Reads with ``errors="ignore"``, so undecodable bytes are dropped
          rather than failing.
        - ``ast.walk`` is used, so nested classes/functions are included in the
          flat ``classes``/``functions`` lists.

    Example:
        >>> node = parse_file(Path("grapher.py"), Path("."))
        >>> node.module
        'grapher'
        >>> "build_graph" in node.functions
        True
    """
```

#### `build_graph(root_path: str) -> dict`

```python
def build_graph(root_path: str) -> dict:
    """Scan a directory and build an internal Python import graph.

    Recursively finds ``*.py`` files (excluding common noise directories),
    parses each into a ``FileNode``, then derives edges between files where one
    module imports another module that also exists inside the scanned tree.

    Args:
        root_path: Directory to scan. Resolved to an absolute path internally.

    Returns:
        dict: A JSON-serializable graph with this shape::

            {
              "nodes": [
                {"id": str, "path": str, "loc": int,
                 "classes": list[str], "functions": list[str],  # capped at 10
                 "num_imports": int},
                ...
              ],
              "edges": [{"source": str, "target": str}, ...],  # deduplicated
              "root": str,            # absolute scan root
              "total_files": int,     # number of parsed files
              "total_loc": int,       # sum of loc across files
            }

    Notes:
        - Skips these directories anywhere in the path: ``__pycache__``,
          ``.venv``, ``venv``, ``env``, ``.git``, ``node_modules``,
          ``migrations``.
        - Only INTERNAL edges are produced; third-party/stdlib imports are
          ignored because they don't match any scanned module.
        - Edge matching is heuristic: an import matches a module if it is equal,
          is a dotted suffix (``mod.endswith("." + imp)``), or the import name
          starts with the module name (``imp.startswith(mod)``). This can yield
          false positives for similarly named modules. See ADR-002.
        - ``total_files`` is ``0`` when no parseable Python is found; the CLI
          treats that as an error and exits.

    Example:
        >>> g = build_graph(".")
        >>> g["total_files"], len(g["edges"])
        (4, 3)
    """
```

### `visualizer.py`

#### `generate_html(graph_data: dict, output_path: str = "codebase_graph.html") -> str`

```python
def generate_html(graph_data: dict, output_path: str = "codebase_graph.html") -> str:
    """Render a graph dict into a self-contained interactive HTML file.

    Serializes the nodes and edges from ``graph_data`` into a single HTML
    document with an embedded D3.js force-directed layout, writes it to
    ``output_path``, and returns that path.

    Args:
        graph_data: The dict returned by ``build_graph`` (must contain
            ``nodes``, ``edges``, ``root``, ``total_files``, ``total_loc``).
        output_path: Destination HTML path. Overwritten if it exists.

    Returns:
        str: The ``output_path`` that was written.

    Notes:
        - The output is self-contained for data but NOT for assets: it loads
          D3.js and Google Fonts from public CDNs, so viewing the file needs
          internet access. See ADR-005.
        - Node/edge data is injected via ``json.dumps`` into the page; treat any
          codebase you graph as trusted input.

    Example:
        >>> g = build_graph(".")
        >>> path = generate_html(g, "out.html")
        >>> path
        'out.html'
    """
```

### `main.py` (CLI handlers)

The Typer command functions (`review_file`, `review_git_diff`, `review_paste`, `watch_file`, `graph_codebase`) are documented behaviorally in [Section 5](#5-cli-command-reference). Two helpers worth noting:

- `get_mode_choice() -> str` — prints the available modes and returns the user's interactive choice (default `"general"`). Called only when `--mode` is omitted on `file`/`paste`.
- `display_review(result: str, mode: str) -> None` — wraps the review text in a Rich `Panel` titled with the mode's human label and renders it as Markdown.

---

## 8. Review Modes

Modes are prompt templates defined in `MODES` in `reviewer.py`. Pass one via `--mode`, or pick interactively.

| Mode | Label | What the model is told to do |
|---|---|---|
| `general` | General Review | Find bugs, comment on code quality, flag performance issues, and give the top 3 concrete quick wins with rewritten snippets. |
| `security` | Security Review | Check injection (prompt/SQL/shell), auth & secrets, input validation, data exposure, and dependency risks; rate overall risk LOW/MEDIUM/HIGH. |
| `explain` | Explain Code | Describe what the code does at a high level, walk through key logic, list assumptions/dependencies, and note what would break it. |
| `refactor` | Refactor Suggestions | Propose structural and pattern improvements and rewrite the most problematic section with real code. |

**To add a new mode:** add an entry to `MODES` with a `label` and a `prompt`. It immediately becomes valid for `--mode`, appears in the interactive picker, and is accepted by `review`/`review_diff`. No other code changes are needed.

---

## 9. The Gemini Integration ("API")

This project has **no HTTP API of its own** — it is a CLI. The only "API" it talks to is Google Gemini, through the `google-genai` SDK. This section documents that integration as if you were integrating with it for the first time.

**What the integration does:** Sends a single text prompt to the Gemini `generate_content` endpoint and returns the text response. One call per review. No streaming.

**Model:** `gemini-2.0-flash` (constant `MODEL` in `reviewer.py`).

**Auth:** API key in the `GEMINI_API_KEY` environment variable, loaded from `.env`. The key is passed to `genai.Client(api_key=...)`. There is no OAuth, no token refresh.

**Request (assembled in `review` / `review_diff`):** a single string built from the selected mode's prompt template, the user's code or diff, and optional context. Conceptually:

```
<mode prompt>
<optional: "Context about this code: ...">

Code:
```
<your code>
```
```

**Response handling:** the SDK returns an object; the code uses `response.text.strip()`. There is no schema validation of the response and no handling of empty/blocked responses (those would raise or return falsy from the SDK).

**Reference call (what the code does under the hood):**

```python
from google import genai

client = genai.Client(api_key="$GEMINI_API_KEY")  # never hardcode the key
response = client.models.generate_content(
    model="gemini-2.0-flash",
    contents="<assembled prompt>",
)
print(response.text)
```

**Failure modes to expect** (all propagate uncaught to the terminal today):

| Cause | Symptom |
|---|---|
| `GEMINI_API_KEY` unset or wrong | Authentication error from `google-genai` on the first call. |
| Quota / rate limit exceeded | Rate-limit error from the SDK. |
| Network unavailable | Connection error from the SDK. |
| Input exceeds context window | API error about input length. |

See [Section 10](#10-error--exit-code-reference) for how the CLI's own errors map to exit codes.

---

## 10. Error & Exit Code Reference

The CLI has **no custom exception classes or numeric error codes**. It surfaces problems in two ways: friendly Rich messages with a `typer.Exit(code)` for expected conditions, and uncaught exceptions for everything else (notably all Gemini SDK failures). Use this table to interpret what you see.

| Message (as printed) | What state caused it | Most common causes | Resolution path |
|---|---|---|---|
| `File not found: <path>` | The path passed to `file`/`watch` does not exist on disk. | Typo in the path; wrong working directory; relative path resolved from somewhere unexpected. | Verify the path with `ls`; pass an absolute path; `cd` into the right directory. |
| `Git error: <output>` | `git diff` exited non-zero (raised `CalledProcessError`). | Not a git repo; bad `--base` ref; git not installed. | Run inside a git repo; confirm the ref exists (`git rev-parse <base>`); install git. |
| `No changes detected in diff.` | `git diff` produced empty output. | No unstaged changes; used default `HEAD` with a clean tree; forgot `--staged`. | Make changes first; use `--staged` for staged-only; pick a different `--base`. Exits 0 (this is not an error). |
| `No code provided.` | `paste` received empty stdin. | Pressed Ctrl+D without pasting; piped empty input. | Paste code before sending EOF, or pipe real content. |
| `Path not found: <path>` | The directory passed to `graph` does not exist. | Typo; wrong drive/path. | Verify the directory exists; pass an absolute path. |
| `No Python files found.` | `build_graph` returned `total_files == 0`. | Pointed at a directory with no `.py`, or all files are inside skipped dirs (`venv`, etc.). | Point at a directory that actually contains importable Python; check the skip list in `grapher.py`. |
| `Stopped watching.` | You pressed Ctrl+C during `watch`. | Intentional stop. | None — this is normal shutdown (exit 0). |
| *(uncaught traceback)* | A Gemini SDK call failed, or `GEMINI_API_KEY` was missing/invalid. | Missing/invalid key; quota exceeded; network down; input too large. | Set a valid key in `.env`; check quota in AI Studio; check connectivity; shrink the input. **Improving this is the top "harden" item** — see [Section 13](#13-known-gaps-gotchas--roadmap). |

**Exit codes:** `0` = success or a benign no-op (empty diff, Ctrl+C during watch). `1` = an expected failure the CLI caught (file/path not found, git error, empty paste, no Python files). Uncaught exceptions exit with Python's default non-zero traceback behavior.

---

## 11. Onboarding Guide for New Contributors

> Welcome. This is a small, readable codebase. You can be productive in under an hour. This guide assumes you know Python but have never touched this repo.

### Set up your environment (exact commands)

```bash
# clone, then:
cd code-review-cli

python -m venv venv
source venv/bin/activate          # macOS/Linux
# venv\Scripts\activate           # Windows PowerShell

pip install -r requirements.txt

cp .env.example .env
# open .env and paste a real Gemini key from https://aistudio.google.com/app/apikey
```

Verify it works end to end:

```bash
# No API key needed — proves the graph path works:
python main.py graph . --no-open

# Needs a valid key — proves the review path works:
python main.py file reviewer.py --mode explain
```

### Running tests

**There are currently no tests and no test framework configured.** If you're adding a feature, you are encouraged to add the first ones. The pure-Python, no-network pieces are the easy wins:

- `grapher.path_to_module`, `grapher.parse_file`, `grapher.build_graph` — deterministic, filesystem-only, perfect for `pytest`.
- `reviewer.review` / `review_diff` — test prompt assembly by monkeypatching `get_client` so no real API call happens.

Suggested first step:

```bash
pip install pytest
mkdir tests
# add tests/test_grapher.py, then:
pytest
```

### The 5 files to read first (in order)

1. **`main.py`** — start here. Every command and the whole user-facing flow live in one file. Reading it tells you everything the tool can do.
2. **`reviewer.py`** — the review engine. `MODES` (the prompts) plus `review`/`review_diff`. This is where AI behavior is defined.
3. **`grapher.py`** — the graph engine's brain. AST parsing and the edge-inference heuristic. Small and self-contained.
4. **`visualizer.py`** — the graph's body. Mostly an embedded HTML/CSS/D3 template; skim the Python wrapper (`generate_html`) and only dive into the template if you're changing the visualization.
5. **`requirements.txt` + `.env.example`** — confirm the dependencies and the single required secret.

### Deployment pipeline

There isn't one. This is a local CLI: there is no CI, no build step, no packaging, no release process, and no `pyproject.toml`. "Deploying" means running `python main.py` after `pip install -r requirements.txt`. If you want CI or a `pip`-installable package, that's net-new work (see [ADR-001](#adr-001-ship-as-a-run-from-source-cli-no-packaging) and [Section 13](#13-known-gaps-gotchas--roadmap)).

### One common mistake new contributors make

**Forgetting the `.env` key and then debugging the wrong layer.** Because `get_client()` builds the client with `api_key=None` when the key is missing, nothing fails at startup — it fails *later* with an opaque auth error from the SDK on the first review. New contributors often assume their code is broken. **Before debugging, run `python main.py graph . --no-open`**: if the graph works but reviews don't, your `.env`/key is the problem, not your code. Also remember `.env` is gitignored, so a fresh clone never has one.

---

## 12. Architecture Decision Records (ADRs)

These ADRs capture the key decisions baked into the current code so future contributors understand the "why" before changing them.

### ADR-001: Ship as a run-from-source CLI (no packaging)

- **Status:** Accepted (reflects current state)
- **Context:** The project is a small personal/utility tool. It needs to be runnable on any machine with Python and editable without a build step. There is no distribution channel and no installed-command requirement.
- **Decision:** Run directly via `python main.py` with a flat module layout and a plain `requirements.txt`. No `pyproject.toml`, console script, or package.
- **Alternatives considered:** (1) Package with `pyproject.toml` + console entry point — rejected as overhead for a single-author utility. (2) `pipx`-installable tool — rejected for now; depends on packaging first.
- **Consequences:** Easier — zero build, instant edits, trivial to read. Harder — no `code-review` command on PATH, no version management, no clean dependency isolation. New risk — users must manage their own venv.
- **Revisit trigger:** The tool gains external users or needs to be installed on machines where editing source is undesirable.

### ADR-002: Infer import edges with string heuristics over AST module names

- **Status:** Accepted (reflects current state)
- **Context:** The graph needs internal dependency edges, but Python imports don't carry full file paths and relative imports are ambiguous without resolving the package. A fully correct resolver is non-trivial.
- **Decision:** Match an import to an internal module if names are equal, the module is a dotted suffix of the import, or the import starts with the module name. Keep only internal matches and dedupe.
- **Alternatives considered:** (1) Full import resolution via `importlib`/`modulefinder` — rejected as heavy for a visualization. (2) Edges only on exact module-name matches — rejected as too sparse for nested packages.
- **Consequences:** Easier — simple, dependency-free, fast. Harder — can produce false-positive edges between similarly named modules; relative imports may be missed. New risk — graphs are "approximately correct," not authoritative.
- **Revisit trigger:** Users rely on the graph for correctness (e.g. impact analysis) rather than a rough overview.

### ADR-003: Do not pin dependency versions (current state)

- **Status:** Accepted — but flagged for revisit
- **Context:** `requirements.txt` lists packages without versions, so installs grab the latest at install time.
- **Decision:** Leave dependencies unpinned for now.
- **Alternatives considered:** Pin exact versions / add a lockfile — the supply-chain-secure default, deferred only because the project is tiny and single-author.
- **Consequences:** Easier — always-current libraries. Harder — non-reproducible builds; a breaking upstream release (e.g. `google-genai`) can break the tool with no code change. New risk — supply-chain and reproducibility exposure.
- **Revisit trigger:** Any second contributor, any CI, or the first "it worked yesterday" breakage. **Recommended action:** pin versions and add a lockfile. (Per repo supply-chain rules, this is the preferred end state.)

### ADR-004: Truncate diffs to 6000 characters

- **Status:** Accepted (reflects current state)
- **Context:** Large diffs can blow past the model's context window and inflate latency/cost. The `diff` command needs a guardrail.
- **Decision:** Send only `diff[:6000]` characters to `review_diff`.
- **Alternatives considered:** (1) No limit — rejected (API failures on big diffs). (2) Token-aware chunking + multi-call synthesis — rejected as too complex for now.
- **Consequences:** Easier — predictable, single-call reviews. Harder — large diffs are silently truncated, so later changes are never reviewed and the user isn't warned.
- **Revisit trigger:** Users review large diffs and miss issues in the truncated tail. Fix: warn on truncation and/or chunk.

### ADR-005: Generated graph loads D3 and fonts from CDNs

- **Status:** Accepted (reflects current state)
- **Context:** The graph should be a single shareable HTML file, but the data and the rendering library are different concerns.
- **Decision:** Inline the graph data as JSON, but load D3.js and Google Fonts from public CDNs.
- **Alternatives considered:** (1) Vendor/inline D3 into the HTML — rejected to keep the file small and the template simple. (2) Server-render an image — rejected; loses interactivity.
- **Consequences:** Easier — tiny output, always-current D3. Harder — the file is not truly offline; viewing requires internet; CDN/network policy can block rendering.
- **Revisit trigger:** Offline or air-gapped usage is needed, or CDN integrity/SRI becomes a requirement.

---

## 13. Known Gaps, Gotchas & Roadmap

Honest list of what's missing or sharp-edged today, roughly ordered by impact. Good first issues for new contributors.

**Harden (correctness / robustness):**

1. **No API key validation or error handling around Gemini.** A missing/invalid key, quota error, or network failure produces a raw traceback. Add a friendly check in `get_client()`/`review()` and a clear message + `typer.Exit(1)`.
2. **Invalid `--mode` fails silently.** `MODES.get(mode, ...)` falls back instead of telling the user they typed an unknown mode. Consider validating against `MODES.keys()` and erroring.
3. **Diff truncation is silent.** When a diff exceeds 6000 chars, warn the user that the tail wasn't reviewed.
4. **No input-size limit on `file`/`paste`.** Only `diff` is capped. Large files can fail at the API; consider a cap or a warning.

**Tooling / process:**

5. **No tests and no CI.** The pure functions in `grapher.py` and prompt assembly in `reviewer.py` are easy, high-value first tests.
6. **Unpinned dependencies.** Pin versions / add a lockfile for reproducible builds (see ADR-003).

**Cleanup:**

7. **`pyperclip` is declared but unused.** Either wire up a "copy review to clipboard" feature or remove it from `requirements.txt`.

**Known gotchas (not bugs, just things to know):**

- The graph's import edges are heuristic and can be slightly wrong (ADR-002).
- Viewing a generated graph needs internet because of CDN assets (ADR-005).
- `watch` calls the API on every save — easy to burn quota.
- `get_client()` is a singleton: changing the key mid-process has no effect, and it isn't thread-safe.

---

*License: MIT. See `LICENSE`.*

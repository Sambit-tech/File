# PRODUCT REQUIREMENTS DOCUMENT

# PocketCode
### A Terminal-Free, Mobile-Native Code Editor for Android

**Version:** 1.0 (Draft)
**Author:** Karan Mishra (ILYMDS)
**Date:** 25 June 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Target Users & Personas](#2-target-users--personas)
3. [Problem Statement](#3-problem-statement)
4. [Functional Requirements](#4-functional-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Technical Architecture](#6-technical-architecture-proposed)
7. [UX & Information Architecture](#7-ux--information-architecture)
8. [Success Metrics](#8-success-metrics)
9. [Phased Roadmap](#9-phased-roadmap)
10. [Risks & Open Questions](#10-risks--open-questions)

---

## 1. Overview

### 1.1 Product Name
PocketCode — a placeholder name pending final branding decision. (Internal codename can change; rest of this document uses "PocketCode.")

### 1.2 One-Line Pitch
A VS Code-inspired source code editor built natively for Android phones — full editing power (file tree, tabs, syntax highlighting, smart search) without a terminal, designed for on-the-go code reading, editing, and light authoring.

### 1.3 Background & Context
Mobile developers and students increasingly want to read, tweak, and review code directly on their phone — fixing a bug on a commute, reviewing a pull request in bed, or continuing a side project away from a laptop. Existing mobile code editors generally fall into two camps:

- **Full IDEs with a terminal** (e.g., CodeAssist, Termux-based setups) — powerful but heavy, complex permission models, and a terminal UI that is cramped and error-prone on a small touchscreen.
- **Lightweight "code viewer" apps** — easy to use but too limited for serious editing (no real file tree, weak search, poor multi-file workflows).

PocketCode targets the gap between these: a serious, fast, VS Code-familiar editing experience, deliberately scoped to exclude a terminal/shell, keeping the product simple, safe, and fast to build and maintain.

### 1.4 Why No Terminal? (Explicit Scope Decision)
This is a deliberate product boundary, not a missing feature. Rationale:

- Terminal UIs are the single biggest mobile-UX failure point in existing competitors — tiny text, awkward key combos (Ctrl/Esc/Tab), and unreliable PTY behavior on Android.
- Removing shell access shrinks the security/permission surface significantly (no arbitrary command execution, simpler sandboxing story).
- It keeps the app's identity focused: PocketCode is an editor, not an IDE-replacement or a dev-ops tool.
- Where users need to "run" something, this is handled by a scoped, sandboxed Run/Preview feature (see 4.5) — not a general-purpose shell.

### 1.5 Goals
1. Ship a mobile-first code editor that feels familiar to VS Code users within the first 60 seconds of use.
2. Support comfortable editing of real codebases (multi-file, multi-folder) entirely with a touch + soft-keyboard workflow.
3. Keep the app lightweight, fast to open, and battery-friendly — no background daemons, no PTY/shell processes.
4. Provide a safe, sandboxed way to preview/run simple code (e.g., HTML/CSS/JS, scripts via a managed runtime) without exposing a raw terminal.
5. Integrate cleanly with GitHub (matching the OAuth Device Flow + REST API pattern already used in the CodeNest AI stack) so PocketCode can double as a lightweight Git client.

### 1.6 Non-Goals (Out of Scope for v1)
- No terminal, shell, or raw command execution of any kind.
- No AI pair-programming / chat-based code generation (this is a pure editor; AI assistant features are a possible separate product — see CodeNest AI — not this one).
- No full debugger (breakpoints, step-through) in v1.
- No desktop/iOS version in v1 — Android only.
- No plugin/extension marketplace in v1 (may be considered post-launch).

---

## 2. Target Users & Personas

### 2.1 Primary Persona — "The Mobile-First Indie Developer"
- Builds side projects, freelances, or studies coding; phone is often the only device available during the day.
- Comfortable with VS Code on desktop; wants the same mental model on mobile.
- Needs to make quick edits, fix small bugs, or review code structure without needing to SSH or run build commands from the phone.

### 2.2 Secondary Persona — "The Code Reviewer / Reader"
- Mostly reads code: reviewing PRs, studying open-source projects, following along with a course.
- Values fast file navigation, search-across-files, and clean syntax highlighting over raw editing power.

### 2.3 Tertiary Persona — "The Student / Learner"
- Learning to code, writing small scripts/snippets, following tutorials on the same device.
- Wants a non-intimidating UI — a terminal would be a barrier, not a feature.

---

## 3. Problem Statement

Existing mobile coding apps force a trade-off: either they bolt a desktop-style terminal onto a phone screen (slow, fiddly, intimidating), or they strip editing down so far that real work isn't possible. There is no widely-loved, terminal-free, VS Code-style editor purpose-built for touch input and small screens.

PocketCode solves this by focusing 100% of design effort on the editing experience — file management, navigation, search, and text manipulation — and handling code execution through a narrow, safe, sandboxed Run/Preview feature instead of a general shell.

---

## 4. Functional Requirements

Each feature includes priority: **P0** (must-have for v1 launch), **P1** (important, can follow shortly after), **P2** (nice-to-have / future).

### 4.1 File & Project Management

#### 4.1.1 File Explorer (P0)
- Collapsible tree view of folders/files, matching VS Code's left sidebar pattern.
- Long-press context menu: rename, delete, duplicate, move, copy path.
- Create new file / new folder inline, with extension-aware default templates (e.g., new `.kt` file gets a package stub).
- Swipe or drag-and-drop to move files between folders (drag-and-drop is P1; swipe-to-move menu is P0).
- Star/pin frequently used files for quick access.
- Search-as-you-type filter within the file tree.

#### 4.1.2 Project / Folder Opening (P0)
- Open a folder from local device storage via Android's Storage Access Framework (SAF) — no need for root or special permissions.
- "Recent Projects" list on the home screen.
- Multi-root workspaces (open more than one top-level folder at once) — P1.

#### 4.1.3 Cloud / Git Sync (P1)
- Clone a GitHub repo directly into the app using OAuth Device Flow (same proven pattern as CodeNest AI) — no terminal git commands required, all via the GitHub REST API.
- Visual diff view, stage/unstage files, commit, push, pull — all through buttons and a diff UI, not git CLI.
- Optional Supabase-backed sync for cross-device project snapshots (mirroring the existing CodeNest AI "Supabase MCP as optional sync" architecture) — P2.

### 4.2 Editor Core

#### 4.2.1 Multi-Tab Editing (P0)
- Open multiple files as swipeable tabs, similar to VS Code's tab strip.
- Unsaved-change dot indicator per tab; tap-and-hold tab for "close others / close all / close to the right."
- Tab overflow handled via horizontal scroll + a dropdown "all open files" list (critical on small screens where 3+ tabs won't fit).

#### 4.2.2 Syntax Highlighting (P0)
- Support common languages out of the box: Kotlin, Java, JavaScript/TypeScript, HTML/CSS, Python, JSON, XML, Markdown, PHP, Dart — covering ILYMDS's own stack and general use.
- Theme support: at least one dark theme (default) and one light theme, VS Code "Dark+"-inspired.
- Bracket-pair colorization and matching-bracket highlight on cursor.

#### 4.2.3 Smart Soft-Keyboard Toolbar (P0 — critical mobile differentiator)
This is one of the most important UX surfaces in the entire app, since there is no physical keyboard with dedicated symbol keys.
- A persistent row above the soft keyboard with one-tap access to: `Tab`, `{`, `}`, `(`, `)`, `[`, `]`, `;`, `"`, `'`, `=`, `<`, `>`, `/`, `\`, `_`, `-`, and Undo/Redo.
- Long-press a symbol key to reveal related variants (e.g., long-press "(" shows "[" "{" "<").
- Language-aware toolbar presets — e.g., showing `< >` and `/` for HTML files, `$` and `{ }` for shell-style templating in JS, etc.
- Swipe left/right on the toolbar to reveal a secondary row of less-common symbols.

#### 4.2.4 Editing Conveniences (P0)
- Auto-indent, auto-closing brackets/quotes, and auto-surround-with-selection (wrap selected text in brackets/quotes).
- Line numbers, current-line highlight, and a minimap (P1) for quick scroll orientation.
- Multi-cursor editing and column selection — P1 (harder on touch, but valuable for power users).
- Code folding (collapse functions/blocks).
- Word-wrap toggle per file type.

#### 4.2.5 Find & Replace (P0)
- In-file find/replace with regex toggle, case-sensitivity toggle, and whole-word toggle.
- Project-wide search ("Search in Files") with results grouped by file, matching VS Code's Ctrl+Shift+F panel — P0.
- Project-wide find-and-replace across multiple files — P1.

#### 4.2.6 Undo / Redo & Autosave (P0)
- Full undo/redo stack per file, persisted even if the app is closed and reopened before saving.
- Configurable autosave (on every keystroke pause, or manual-save-only mode for users who prefer explicit control).

### 4.3 Navigation & Code Intelligence

#### 4.3.1 Outline / Symbol Navigation (P1)
- Per-file outline view listing functions, classes, and variables for quick jump-to-symbol, similar to VS Code's Outline panel.

#### 4.3.2 Go to Line / Go to File (P0)
- Quick "Go to Line" (Ctrl+G equivalent) and a fuzzy "Go to File" command palette-style search (Ctrl+P equivalent), both reachable via a single floating action button.

#### 4.3.3 Basic Language Intelligence (P1–P2)
- Bracket/scope highlighting and basic auto-complete from in-file tokens (no full language server in v1) — P1.
- Full Language Server Protocol (LSP) integration for real autocomplete/diagnostics — P2, flagged as a major post-v1 investment, not a v1 commitment.

### 4.4 Settings & Customization
- Font family (monospace options) and font size slider, with pinch-to-zoom in the editor as a quick alternative — P0.
- Theme picker (dark/light + a couple of accent variants) — P0.
- Keybinding-equivalent toolbar customization — reorder/add/remove symbol keys — P1.
- Tab size & indentation style (spaces vs tabs) per project, with auto-detection from existing files — P1.

### 4.5 Run / Preview (Sandboxed — Not a Terminal)
To give users a sense of output without opening a shell, PocketCode offers a narrow, purpose-built execution surface:

- **Web Preview (P0):** for HTML/CSS/JS projects, render the page in an embedded WebView with hot-reload on save — zero shell involved, fully sandboxed.
- **Snippet Runner (P1):** for single-file scripts in a small set of supported languages (e.g., Python, JS via a bundled/managed runtime), run the file and show stdout/stderr in a read-only output panel — visually similar to VS Code's Output panel, but it is **not** an interactive shell: no stdin, no arbitrary commands, no `cd`/`ls`/process control.
- **Explicit exclusion:** no interactive REPL, no package manager commands (`npm install`, `pip install`, etc.) run from within the app in v1. If this is needed later, it should be revisited as a deliberate, separately-scoped feature — not added quietly through the back door of the Run panel.

### 4.6 Light Productivity Touches (P2)
- Optional reminder notifications (e.g., "resume editing" nudges) — low priority, not core to the editor experience.
- Export/share a file or whole-project zip via Android's native share sheet.

---

## 5. Non-Functional Requirements

### 5.1 Performance
- Cold start under 2 seconds on a mid-range Android device (e.g., Snapdragon 6-series class).
- Smooth scrolling/typing at 60fps for files up to 10,000 lines; graceful degradation (virtualized rendering) beyond that, rather than a hard limit.
- No noticeable input lag on the soft keyboard — this is the #1 thing that will make or break perceived quality.

### 5.2 Reliability
- No data loss on app kill, crash, or low-battery shutdown — autosave/undo-history must survive process death (persisted to disk, not just memory).
- Large file handling: warn (not crash) when opening files above a configurable size threshold (e.g., 5MB).

### 5.3 Security & Privacy
- No arbitrary code execution outside the narrow, sandboxed Run/Preview feature described in 4.5.
- GitHub OAuth tokens stored using Android EncryptedSharedPreferences / Keystore, never in plaintext.
- Storage Access Framework (SAF) used for file access — no broad "All files access" permission requested unless the user explicitly opts in for a specific advanced use case.

### 5.4 Compatibility
- Android 8.0 (API 26) and above.
- Built AppCompat-only with XML layouts — no Jetpack Compose — to stay consistent with ILYMDS's existing CodeAssist-based mobile build workflow.
- Support both phone and tablet form factors, with the file tree becoming a permanent side panel on wider screens (≥ 600dp width) rather than a drawer.

### 5.5 Accessibility
- Scalable font sizes respecting system accessibility text-scaling settings, independent of the in-editor font-size control.
- Sufficient color contrast in both themes (WCAG AA minimum) for syntax highlighting tokens.

---

## 6. Technical Architecture (Proposed)

### 6.1 Platform & Stack
- Language: Kotlin.
- UI: AppCompat + XML layouts (no Compose), consistent with existing CodeNest AI / Bloody Novel build conventions for CodeAssist compatibility.
- Editor component: a CodeView/EditText-based custom editor (e.g., built on top of an open-source code-editor view component) extended with the syntax-highlighting and toolbar requirements above, rather than embedding a heavyweight web-based editor like Monaco (which would hurt startup time and battery life on mobile).
- File access: Android Storage Access Framework (SAF) via DocumentFile / DocumentsContract APIs.

### 6.2 Data & Storage
- Local-first: all files remain on-device; the app edits real files through SAF, not a virtualized copy, to avoid sync conflicts.
- App-internal state (open tabs, undo history, recent projects, settings) stored in a local database (Room) for crash-safe persistence.
- Optional Supabase project as a P2 sync layer for settings/snapshots across devices — mirroring the existing CodeNest AI "Supabase MCP as optional sync" pattern, but strictly optional and off by default.

### 6.3 Git / GitHub Integration
- OAuth Device Flow + GitHub REST API — directly reusing the proven CodeNest AI authentication architecture rather than designing a new flow.
- All git operations (clone, diff, commit, push, pull) implemented via REST API calls and local diff computation, not by shelling out to a git binary — keeping this fully terminal-free per the core product decision.

### 6.4 High-Level Module Breakdown

| Module | Responsibility |
|---|---|
| `explorer` | File tree, SAF integration, file CRUD operations |
| `editor-core` | Text buffer, undo/redo, syntax highlighting engine, soft-keyboard toolbar |
| `tabs` | Open-file/tab state management, autosave coordination |
| `search` | In-file and project-wide find/replace indexing |
| `git-sync` | GitHub OAuth Device Flow, REST API calls, diff/commit/push UI |
| `run-preview` | Sandboxed WebView preview + scoped snippet runner (no shell) |
| `settings` | Themes, fonts, keybinding/toolbar customization, persistence via Room |

---

## 7. UX & Information Architecture

### 7.1 Primary Navigation Model
- Left edge-swipe (or hamburger icon) opens the File Explorer drawer — mirrors VS Code's sidebar, adapted to a drawer pattern for phone screens.
- Top tab strip for open files, horizontally scrollable.
- Bottom toolbar: persistent symbol row directly above the soft keyboard when editing; replaced by a standard bottom nav (Explorer / Search / Git / Run / Settings) when the keyboard is hidden.
- Single floating action button (FAB) for "Go to Line / Go to File" command palette, reachable from anywhere.

### 7.2 Key Screens
1. **Home / Recent Projects** — list of recently opened folders + "Open Folder" and "Clone from GitHub" entry points.
2. **File Explorer (drawer)** — tree view with search filter and context menus.
3. **Editor** — tab strip + text area + symbol toolbar.
4. **Search Panel** — in-file and project-wide search/replace.
5. **Git Panel** — changed-files list, diff viewer, commit message box, push/pull buttons.
6. **Run/Preview Panel** — WebView preview or read-only output console.
7. **Settings** — theme, font, toolbar customization, autosave behavior.

### 7.3 Design Language
- Visually inspired by VS Code's Dark+ theme (dark, low-glare, syntax colors familiar to anyone coming from desktop VS Code) as the default theme.
- Information density favors touch targets — slightly larger tap areas than desktop VS Code, since this is the core mobile adaptation challenge.

---

## 8. Success Metrics

| Metric | Target (first 3 months post-launch) |
|---|---|
| Day-1 retention | ≥ 35% of new installs open the app again the next day |
| Avg. session length | ≥ 4 minutes (indicates real editing, not just a quick look) |
| Crash-free sessions | ≥ 99.5% |
| Cold start time | Under 2 seconds on mid-range devices |
| Files opened per session | ≥ 2 (signals multi-file project usage, not single-snippet viewing) |

---

## 9. Phased Roadmap

### Phase 1 — Core Editor (MVP)
- File explorer (SAF-based), multi-tab editing, syntax highlighting, smart keyboard toolbar, find/replace, undo/redo, autosave.
- Goal: a genuinely usable terminal-free editor, even with zero Git/Run features.

### Phase 2 — Git & Search
- GitHub OAuth Device Flow integration, diff viewer, commit/push/pull, project-wide search.

### Phase 3 — Run/Preview & Polish
- Sandboxed Web Preview, Snippet Runner, theme/customization expansion, outline/symbol navigation.

### Phase 4 — Post-Launch Exploration (Not Committed)
- LSP-based autocomplete, multi-root workspaces, plugin system, Supabase cross-device sync — each to be scoped as its own mini-PRD if pursued.

---

## 10. Risks & Open Questions

- **Risk:** Custom syntax-highlighting editor view may be harder to get smooth/performant than expected on low-end devices. *Mitigation:* prototype the editor-core module first, before any other feature, and benchmark on a low-end test device early.
- **Risk:** Users may expect a terminal anyway (competitor habit) and bounce off when they don't find one. *Mitigation:* clear onboarding messaging framing PocketCode as "the editor without the clutter," not as a lesser IDE.
- **Open question:** Should the Snippet Runner (4.5) support more than 1–2 languages at launch, or stay extremely narrow (e.g., JS only) to reduce sandboxing complexity? Recommend starting JS/Web-only and expanding based on demand.
- **Open question:** Is GitHub-only Git support sufficient for v1, or is GitLab/Bitbucket needed soon after? Recommend GitHub-only for v1, consistent with the existing CodeNest AI integration already built.

---

*End of Document.*

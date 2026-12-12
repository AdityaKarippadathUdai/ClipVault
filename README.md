<div align="center">

# 📋 ClipVault

### Your snippets and clipboard notes, organized on your desktop.

ClipVault is an offline-first desktop app for saving, editing, organizing, and reusing code snippets and text. It is built with Electron, React, TypeScript, and SQLite.

[![GitHub stars](https://img.shields.io/github/stars/AdityaKarippadathUdai/ClipVault?style=for-the-badge&logo=github&label=Stars)](https://github.com/AdityaKarippadathUdai/ClipVault/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/AdityaKarippadathUdai/ClipVault?style=for-the-badge&logo=github&label=Issues)](https://github.com/AdityaKarippadathUdai/ClipVault/issues)
[![License](https://img.shields.io/github/license/AdityaKarippadathUdai/ClipVault?style=for-the-badge&label=License)](LICENSE)
![Electron](https://img.shields.io/badge/Electron-43-47848F?style=for-the-badge&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

<br />

<a href="https://github.com/AdityaKarippadathUdai/ClipVault">
  <img src="assets/clipvault-live-demo.svg" alt="Animated illustration of ClipVault organizing and copying a code snippet" width="900" />
</a>

<sub>Animated product illustration — the preview is not a live connection to the app.</sub>

</div>

---

## What is ClipVault?

ClipVault brings reusable code and text into one desktop workspace. Save a snippet with its language, tags, and folder; find it later; edit it in Monaco; then copy or duplicate it when you need it again. A separate clipboard-history view helps you review and reuse captured text.

The app is designed to work locally. Snippets, folders, clipboard entries, and preferences are stored on your computer using SQLite and local app storage. ClipVault does not require an account or a hosted service.

## Features

### Snippet workspace

- Create, edit, duplicate, copy, and organize snippets.
- Edit code in the Monaco Editor with language-aware highlighting.
- Set a language, description, tags, and folder for each snippet.
- Mark snippets as favorites or pinned, and restore items from Trash.
- Browse Workspace, Favorites, Recent, Clipboard History, and Trash.
- Switch between grid and list views and sort snippets by available fields.

### Folders and discovery

- Create root folders and nested subfolders.
- Search snippets and narrow your workspace with folder, language, and tag filters.
- Use the command palette to find snippets and perform quick actions.
- Resize or collapse the navigation sidebar and editor panel.

### Clipboard history

- Review text entries classified as code, text, links, or JSON.
- Search and filter entries, copy them again, or remove individual entries.
- Convert an entry into a saved snippet.
- Clear clipboard history when you no longer need it.

### Preferences and backups

- Choose a theme and adjust editor font size, word wrapping, and the default language.
- Export snippets and folders as a JSON backup and import snippets from a JSON backup.
- Keep application data in the local app database; no cloud sync is configured.

### Supported editor languages

TypeScript, JavaScript, Python, Shell, SQL, Dockerfile, JSON, YAML, HTML, CSS, Java, C++, Go, Rust, and Markdown.

## How it works

<div align="center">
  <img src="assets/clipvault-workflow.svg" alt="Workflow diagram: create a snippet, edit and organize it, find it, then copy or reuse it from clipboard history" width="900" />
</div>

Create a snippet or turn a clipboard entry into one, add the language and organization details, then search and copy it when it is useful again. The diagram is an illustrative workflow, not an app recording.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+K` / `⌘K` | Open or close the command palette |
| `Ctrl+Shift+V` / `⌘⇧V` | Show ClipVault |

The system shortcut is registered by Electron. Whether it is available can depend on whether another application or the desktop environment already uses the same combination.

## Get started

### Requirements

- Node.js and npm
- A supported desktop environment for Electron

### Install dependencies

```bash
git clone https://github.com/AdityaKarippadathUdai/ClipVault.git
cd ClipVault
npm install
```

### Run the desktop app

Build the renderer and Electron main process, then launch the app:

```bash
npm run build
npm run electron
```

For renderer-only development, run Vite in one terminal:

```bash
npm run dev
```

Then in another terminal, launch Electron:

```bash
npm run electron
```

When the Vite server is available on port `3000`, Electron loads it; otherwise, it loads the built renderer. `npm run dev` by itself starts the web development server, not the desktop shell.

## Build and package

```bash
# Type-check the TypeScript project
npm run lint

# Build the web renderer and Electron main/preload bundles
npm run build

# Build and package the configured Linux x64 .deb
npm run dist
```

Additional packaging scripts are available:

```bash
npm run build:linux
npm run build:win
npm run build:mac
```

These call Electron Builder for the named target; package on the target operating system where possible. The default `dist` script specifically packages a Linux x64 Debian installer. Artifacts are written to `release/`.

## Data and privacy

- Electron initializes a local SQLite database named `clipvault.db` in the app data directory; renderer state is also persisted locally.
- The renderer and main process communicate through a preload bridge with context isolation enabled.
- No remote account or cloud backend is part of the current application.
- JSON backup files are created locally when you choose Export. Keep those files somewhere safe if they contain private code or text.

Clipboard history is intended for text. Avoid copying passwords, access tokens, or other sensitive material into clipboard history.

## Project layout

```text
ClipVault/
├── electron/
│   ├── database/       # SQLite initialization
│   ├── ipc/            # Main-process handlers
│   ├── repositories/   # Database access
│   ├── main.ts         # Electron window and app lifecycle
│   └── preload.ts      # Isolated renderer bridge
├── src/
│   ├── components/     # UI, editor, navigation, and settings
│   ├── data/           # Initial sample data
│   ├── pages/          # App views
│   ├── services/       # Renderer-side services
│   ├── store/          # Zustand state
│   └── types/          # Shared application types
├── assets/
│   ├── clipvault-live-demo.svg
│   ├── clipvault-architecture.svg
│   └── clipvault-workflow.svg
└── scripts/            # Build helpers
```

## Architecture

<div align="center">
  <img src="assets/clipvault-architecture.svg" alt="Architecture diagram showing the React renderer, Zustand local state, isolated preload bridge, Electron main process, and SQLite database" width="900" />
</div>

The renderer runs the React interface and persists its Zustand state locally. Electron exposes selected main-process operations through an isolated preload bridge; those IPC handlers can use the local SQLite database. The SVG is a high-level view of these boundaries, not a network or runtime monitor.

## Tech stack

| Area | Tools |
| --- | --- |
| Desktop runtime | Electron |
| UI | React, TypeScript, Vite |
| Code editor | Monaco Editor |
| Local database | SQLite via `better-sqlite3` |
| Renderer state | Zustand |
| Packaging | Electron Builder |

## Contributing

Bug reports and pull requests are welcome. For a substantial change, please open an issue first to discuss the intended behavior.

1. Fork the repository and create a feature branch.
2. Install dependencies with `npm install`.
3. Make and test your change.
4. Open a pull request with a concise description and screenshots for UI changes.

## License

ClipVault is distributed under the MIT License. See [LICENSE](LICENSE).

## Author

**Aditya Karippadath Udai** · [GitHub](https://github.com/AdityaKarippadathUdai)

<div align="center">

If ClipVault is useful to you, consider leaving a ⭐ on GitHub.

Made with ❤️ using Electron, React, and TypeScript

</div>

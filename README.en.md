<p align="center"><img src="docs/assets/logo.svg" alt="vxtop" width="236"></p>

<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://vxtop.github.io">
  <img src="docs/hero.webp" width="100%" alt="vxtop: folders and programs as 3D cubes, with live activity on your computer">
</a>

<h1 align="center">vxtop</h1>

<p align="center"><b>A read-only 3D observatory of your computer.</b></p>

<p align="center">
  <a href="https://vxtop.github.io"><img src="https://img.shields.io/badge/web-vxtop.github.io-0ea5a4?style=flat-square" alt="Website"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square" alt="Apache 2.0 license"></a>
  <img src="https://img.shields.io/badge/Node.js-18.15%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18.15+">
  <img src="https://img.shields.io/badge/three.js-bundled-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
  <a href="https://github.com/vxtop/vxtop/releases/latest"><img src="https://img.shields.io/github/v/release/vxtop/vxtop?style=flat-square&label=release" alt="Latest release"></a>
</p>

<p align="center"><a href="docs/en/guide.md">Guide</a> · <a href="docs/guia.md">Guía (ES)</a> · <a href="docs/architecture.md">Architecture</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="ROADMAP.md">Roadmap</a></p>

## What it is

Every folder is a cube of 27 cells, every open program another cube, and what is being used *right now* lights up and moves: by you, by other programs, or by an AI agent such as Claude Code.

File managers show *where* things are. vxtop shows *what is happening*: which folders are being written, which program is touching them, what an AI agent is reading or editing, and how big and how old everything is, at a glance, in one space you can orbit, zoom and click.

It only **observes**. It never creates, changes or deletes anything it looks at and never acts on processes or the system.

> **Looking to talk to Claude in 3D space?** That is [Prisma](https://github.com/vxtop/prisma), a separate project that grew out of vxtop ([website](https://vxtop.github.io/prisma/)). vxtop only observes.

## Features

- **Folders as data cubes**: 27 cells, file type × depth × age. Size, recency and activity are visible without opening anything.
- **Live**: only what is in use now. A folder appears when something touches it and fades out 8 s after the last activity. Every moving dot is a real file event, coloured by who did it: amber for Claude, teal for you, grey-blue for other programs.
- **Programs as cubes**: size is memory, lit cells are CPU, with the real app icon. The one in front of you gets an amber halo.
- **Hover preview**: point at a folder to see, in miniature, the windows of the programs using it and the images, videos and texts being touched.
- **AI aware**: follows Claude Code sessions: what they read, search and write, file by file.
- **Five views**: Space, System (processes and network), Tasks (a 3D task manager), Tree (like `tree`, every folder a cube) and a file viewer (code, images, video, audio, PDF, 3D models).
- **Indexes for whole drives**: millions of files, kept up to date in the background.
- **MCP server**: an AI can open folders as cubes and observe them.
- **No dependencies, offline**: plain Node.js and a bundled three.js. Nothing leaves your machine.

## Preview

![vxtop: folders and programs as cubes, live](docs/assets/demo.gif)

| Selected folder | Tree view |
|---|---|
| ![Selected folder](docs/assets/selected.png) | ![Tree view](docs/assets/tree.png) |

## Getting started

Requirements: [Node.js](https://nodejs.org) 18.15+ and Chrome or Edge. Windows is the most complete platform; Linux works; macOS is untested.

```bash
npx github:vxtop/vxtop            # live view of the whole machine
npx github:vxtop/vxtop C:\code\my-project --expand
```

Or clone it:

```bash
git clone https://github.com/vxtop/vxtop.git
cd vxtop
node server.js            # opens http://127.0.0.1:4827/
```

On Windows, double-click **`vxtop.vbs`** for a console-free app window that closes everything when you close it.

| Option | |
|---|---|
| `[folder ...]` | open these folders as cubes (default: live view) |
| `--expand` | also open their subfolders |
| `--port 4827` | port to listen on (127.0.0.1 only) |
| `--no-open` | don't open the browser |
| `--no-live` | no live view (don't watch the drives) |

**Controls:** one click selects, centres and opens · hover shows what is in use · drag to orbit, right-drag to pan, wheel to zoom · `H` frame all · `V` System · `T` Tasks · `A` Tree · `?` help.

Want to try it without showing your own files? `npm run demo` opens a fictional studio (projects, photos, documents).

Everything else is in the [guide](docs/en/guide.md).

### For AI agents (MCP)

```bash
claude mcp add vxtop -- node /path/to/vxtop/mcp.js
```

Tools include `vxtop_open`, `vxtop_observe`, `vxtop_cube`, `vxtop_file`, `vxtop_system` and `vxtop_focus`. The full list is in the [guide](docs/en/guide.md#for-an-ai-mcp).

## How it works

It is a local web app: a Node.js server (`server.js`) that **reads** the machine and a three.js client that draws it, with no npm dependencies and no build step. Drive indexes are built in a worker thread (`indexer.js`), on Windows a PowerShell helper (`pshost.ps1`) provides windows, icons and open files, and the MCP server (`mcp.js`) talks to the server over HTTP with a token.

The client is a single ES module split into ordered files (`public/js/NN-*.js`); the server concatenates them with a source map. Details in [architecture](docs/architecture.md).

### Privacy and safety

- Listens on `127.0.0.1` only. Every API call needs a per-session token; cross-origin requests are refused.
- Read-only: the only folder it writes to is its own (`~/.vxtop`: indexes, scenes, token).
- Live images of your windows are **off** until you allow them, and never leave your machine.
- Runs without administrator rights. Clicking the *read-only* badge restarts it with admin rights (Windows asks) to see the DNS cache and per-process open files.
- Side effects of the OS itself: reading a file updates its last-access time, and OneDrive downloads cloud-only files that are read.

More in [SECURITY.md](SECURITY.md).

### Development

```bash
npm test             # smoke test, no browser
npm run test:e2e     # interaction test in headless Chrome
npm run check        # syntax check
npm run demo         # a fictional studio to try or show vxtop without your own files
```

How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE) © 2026 virtuanista. You may use, modify and share vxtop, also commercially, as long as you keep the copyright and the [NOTICE](NOTICE) file (that is, credit the author) and state what you changed.

---

<p align="center">Made by <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/en/">Portfolio</a> · <a href="https://virtuanista.github.io/en/p/vxtop/">Project page</a></p>

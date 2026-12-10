# QuantBoard

Quantrinity's infinite collaborative whiteboard, live at
[board.quantrinity.in](https://board.quantrinity.in).

QuantBoard is a fork of [Excalidraw](https://github.com/excalidraw/excalidraw)
(MIT). It keeps the upstream editor and adds Quantrinity branding and ecosystem
integration in the app shell.

## Features

- Infinite canvas with zoom, pan and a minimap.
- Hand-drawn style shapes, arrows and text, in light or dark mode.
- Real-time collaboration with end-to-end encryption.
- Local-first: autosaves to the browser and works offline as a PWA.
- Mermaid-to-diagram, charts from pasted data, images and shape libraries.
- Export to PNG, SVG, clipboard or the open `.excalidraw` JSON format.

## Repository layout

| Path                 | Contents                                              |
| -------------------- | ----------------------------------------------------- |
| `excalidraw-app/`    | The QuantBoard web app (branding, PWA, collaboration) |
| `packages/`          | Upstream Excalidraw editor packages (unmodified)      |
| `examples/`          | Upstream embedding examples                           |
| `REPO_MANIFEST.json` | Ecosystem metadata: ports, upstream, integrations     |

## Local development

Requirements: Node.js >= 22.13 and pnpm >= 11.

```bash
pnpm install
pnpm start          # dev server
```

The Quantrinity ecosystem assigns QuantBoard web port **3022**
(see `REPO_MANIFEST.json`).

## Configuration

Copy `.env.quantrinity.example` and fill in values for your environment:

| Variable         | Purpose                         | Default                          |
| ---------------- | ------------------------------- | -------------------------------- |
| `QUANTID_ISSUER` | QuantID OIDC issuer for sign-in | `https://id.quantmail.in/oidc`   |
| `QUANTDRIVE_URL` | QuantDrive scene/asset storage  | `https://drive.quantrinity.in`   |
| `QUANTI_AI_URL`  | Quanti AI endpoint              | `https://ai.quantrinity.in/v1`   |

These variables are declared for upcoming integration work; the app shell does
not read them yet.

## Checks

```bash
pnpm test:typecheck
pnpm test:code
pnpm test:app --watch=false
pnpm build:app
```

CI runs the same steps plus brand and license guards in
`.github/workflows/quant-ci.yml`.

## License and attribution

QuantBoard is distributed under the MIT License. The upstream
[`LICENSE`](./LICENSE) (Copyright (c) 2020 Excalidraw) is kept unchanged, and
[`NOTICES.txt`](./NOTICES.txt) records the upstream attribution.

QuantBoard is not affiliated with or endorsed by the Excalidraw project or
Excalidraw+.

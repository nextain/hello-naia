# Hello Naia — the simplest installable panel

A hello-world installed panel for Naia OS, and a starting point for building your own.
It greets you and logs one behavior event through the Naia bridge. Non-AI (no AI tools).

## Install

In the Naia shell, ModeBar **+ → Git URL**:

    https://github.com/nextain/hello-naia.git

Or ask Naia: "install the panel from https://github.com/nextain/hello-naia.git".

During development you can also copy this folder into `~/.naia/panels/hello-naia/`.

## Files
- `panel.json` — manifest
- `index.html` — UI + one bridge call (rendered in an iframe)
- `icon.svg` — tab icon

## Docs
- Spec: https://github.com/nextain/naia-os/blob/main/docs/panel-spec.md
- Guide: https://github.com/nextain/naia-os/blob/main/docs/panel-development-guide.md

## Coming
In-app panel development & publishing via the Workspace panel is planned.

## License
Apache-2.0

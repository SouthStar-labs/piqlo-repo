# piqlo-repo

**Fork this repo, and add your own Piqlo packages.**

`piqlo-repo` is the public registry for [Piqo Place](https://github.com/SouthStar-labs/piqo). It stores packaged apps, SPF libraries, and tools built with the **Piqlo Packager** — not raw source trees.

## Author

Packages in this registry are published by **SouthStar Labs** unless noted otherwise in each package profile.

## How to publish your package

1. Create a Piqlo project with `src/` and `piqlo.json` (see the main `piqo` repo `docs/piqlo.md`).
2. Build artifacts with **Piqlo Packager**:
   ```bash
   piqlo-packager build --project-dir ./my-app --out-dir dist
   ```
3. Fork this repository.
4. Create a folder: `packages/<your-slug>/`
5. Drop **only** these files into that folder:
   - `<slug>.piqlo.app` (compressed bundle)
   - `<slug>.piqlo.profile` (store metadata)
6. Update `catalog.json` with your package entry (or run `piqlo-packager publish`).
7. Open a pull request.

## Install packages

Use **Piqo Place** (raylib app-store UI) or point it at a local clone of this repo:

- Default repo path can be set in **Settings**
- Browse Apps, SPF Libraries, and Tools
- Install with one click

## Package kinds

| Kind | Description |
|------|-------------|
| `app` | Runnable Piqo script bundle |
| `spf-library` | Shared Piqo File library for hosts |
| `tool` | Interpreter, packager, or utility metadata |

## License

This registry is licensed under the **SouthStar Freedom License v1.1** — see [LICENCE](LICENCE).

## Links

- [Piqo language & interpreter](https://github.com/SouthStar-labs/piqo)
- SouthStar Labs

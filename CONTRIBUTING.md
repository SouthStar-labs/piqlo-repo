# Contributing Piqlo packages

Thank you for contributing to the Piqlo ecosystem.

## Requirements

- Use **Piqlo Packager** to produce `.piqlo.app` and `.piqlo.profile` files.
- Set `"author": "SouthStar Labs"` or your own name in `piqlo.json` (displayed in Piqo Place).
- Do **not** submit raw `src/` folders — only packaged artifacts.
- One package per folder under `packages/<slug>/`.

## Steps

1. Fork `piqlo-repo`.
2. Add `packages/your-slug/your-slug.piqlo.app` and `your-slug.piqlo.profile`.
3. Add or update your entry in `catalog.json`.
4. Open a PR with a short description and category.

## SPF libraries

For `kind: "spf-library"`, list `spf_files` in your profile so Piqo Place can import them in order.

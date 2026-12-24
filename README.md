# Gooclaim OS documentation

The public documentation site for Gooclaim OS, built with [Mintlify](https://mintlify.com).

- Pages are `.mdx` files; the navigation is in `docs.json`.
- Every push to `main` is published at once. Push only finished pages that are safe for
  anyone to read.
- Every statement on a page must be true of the product as it runs today.

## How we write

- **For customers:** what it does and how to use it. Keep internal detail out.
- **One name for one thing.** Use the words in `glossary.mdx` and the labels on the screen.
- **One pattern:** a sentence on what the page is for, a diagram where it helps, short sections, then
  **Related**.
- **Diagrams** are Mermaid, with short labels, so they read on a phone.
  Their look is in `style.css`. Give a box a class for who acts: `:::member`, `:::team`, `:::os`
  (Gooclaim OS) or `:::stop` (needs attention). No class = the organisation's own step or system.
- **Screenshots** show sample data only, never a real or test organisation.

Preview locally:

```bash
npm i -g mint
mint dev
```

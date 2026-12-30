# twinDocs

A static site generator with an online tree, an offline copy and a PDF book, and the
tools that check, compare and measure what it builds. It builds the
[twinBASIC documentation](https://docs.twinbasic.com), whose
[repository](https://github.com/twinbasic/documentation) has it as the submodule
`modules/twinDocs`. The maintainers' notes start at [WIP.md](WIP.md).

| Folder | What it holds |
|---|---|
| [builder/](builder/README.md) | `tbdocs`, the generator: its tasks, renderer, themes and plug-in interface |
| `book/` | the PDF book's typesetter and its fonts |
| [lib/](lib/README.md) | modules the other folders share, and the site's own tools |
| `scripts/` | the gates, and the tools that build, compare and measure |
| `test/` | the unit tests, run with `node --test`, and their fixtures |
| `jobs/` | the job files of the gates and of a timing run, for this repository's own site |
| [perf/](perf/README.md) | the lab notebook: rigs that measured one thing once |

`npm ci` installs what [package.json](package.json) lists. A site that has the engine as a
submodule names its folder as a workspace in its own `package.json`, so `npm ci` at the site's
root installs both.

**Nothing here imports the site's code** ([biome.jsonc](biome.jsonc) refuses it). What the engine needs to know of the site it
reads from two files of the site's:

- `_config.yml` in the source tree, for the build: its theme, its plug-ins, its settings;
- `twindocs.site.mjs` at the repository root, for the gates and tools: the gates it runs,
  the pages the accessibility scan samples, the sources a build depends on
  ([scripts/lib/site.mjs](scripts/lib/site.mjs) says what each part is).

This repository has a small site of its own, `docs/`, over which its gates run:

    build.bat && check.bat && test.bat

Those are, on any system:

    node builder/tbdocs.mjs --src docs --check-audit-index
    node scripts/run_gates.mjs

In a site's repository, `tbdocs.mjs` is started in the site's root, and a tool's usage text names
it by its path from there. The comments and the notes here name files from this folder.

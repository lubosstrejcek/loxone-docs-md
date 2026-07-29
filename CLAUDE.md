# CLAUDE.md

Guidance for Claude Code (claude.ai/code) in this repository.

## What this is

An **unofficial markdown conversion of Loxone's public Miniserver documentation** — 85 `.md` files,
plus `pms-access-api.json` and a few YAML files. It is a **reference corpus, not a project**: no
code, no build, no tests, no dependencies. Nothing here executes.

Its purpose is to be *readable by an agent*. The PDFs it derives from are not; these files are. When
working on Loxone integrations elsewhere (`LoxoneNative`, `Loxone-Mammotion`, the Loxone Modbus notes
in `~/.claude/docs/energy.md`), this repo is the thing to consult for protocol detail.

## How it is organised

`README.md` is the index and the only navigational entry point — **read it first**, then open the one
file you need. Each file is deliberately **self-contained**: they repeat context rather than
cross-referencing, so a single file can be opened cold without reading the rest. Preserve that when
editing; don't "DRY up" the docs by replacing repeated context with links.

Main areas: protocol and wire format (`communicating-with-the-miniserver.md`), user management
webservices, required ports and domains, the `LoxAPP3.json` structure-file format (`structure-file/`),
API commands, operating-mode schedule, LoxPLAN function blocks, and `community/` notes.

`structure-file/` documents the **format** of `LoxAPP3.json` — it is not a copy of any real
Miniserver's file. Don't paste an actual structure file in; those contain a specific installation's
layout and user data.

## Rules for changing anything here

1. **This is a derivative of copyrighted Loxone material.** It exists as a distilled, rewritten
   markdown conversion — never commit the source PDFs, extracted raw text dumps, or verbatim
   wholesale copy. Same rule as the other doc-derived repos: distill, attribute, don't mirror.
2. **It is "unofficial" and must stay labelled that way.** Loxone can change the protocol without
   notice; anything here may be stale. Don't present it as authoritative in downstream docs.
3. **Don't add code to this repo.** If a script would help (a parser, a converter), it belongs in the
   consuming repo, not here. Keeping this corpus code-free is what makes it safe to read wholesale.
4. Keep new files self-contained and add them to the `README.md` index in the same commit — an
   unindexed file is effectively invisible.

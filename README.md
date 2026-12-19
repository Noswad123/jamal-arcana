# Jamal Arcana

Beautiful local-first tools for navigating your machine, summoning workflows, and shaping knowledge.

Jamal Arcana is the umbrella and documentation home for the fantasy-inspired tool ecosystem that grew out of my personal setup.

It is not the source repository for each package. Each tool lives in its own repository with its own installation path, release cadence, and issue tracker. Jamal Arcana explains the shared design language, package boundaries, lore, and integration recipes.

Repository identity: this ecosystem repository is being prepared for the target name [`Noswad123/arcana`](https://github.com/Noswad123/arcana); it is still `Noswad123/jamal-arcana` on GitHub. These docs are rename preparation, not proof that the remote changed. **Jamal Arcana** remains the display name. Homebrew distribution is separate: [`Noswad123/homebrew-arcana`](https://github.com/Noswad123/homebrew-arcana), which the tap name `Noswad123/arcana` resolves to.

## Tools

| Tool | Purpose | Repo |
| --- | --- | --- |
| `wisp` | Open a command in a floating terminal window | [`Noswad123/wisp`](https://github.com/Noswad123/wisp) |
| `waystone` | Save, fuzzy-pick, copy, and open frequently used paths | [`Noswad123/waystone`](https://github.com/Noswad123/waystone) |
| `wyrm` | Dragon-hoard terminal file manager for browsing and managing local files | [`Noswad123/wyrm`](https://github.com/Noswad123/wyrm) |

Planned/adjacent tools that may stay in their own repositories:

| Tool | Purpose |
| --- | --- |
| MindWeaver | Notes, todos, cheatsheets, and local knowledge |
| Djinn | Shell alias/function discovery |
| Ideomancer | Project manifests and validation workflows |
| Kitsune (`kit`) | Named, composable working-session kits for multiplexers |

## Design principles

1. **Modular by default** — every tool should work on its own.
2. **Composable by convention** — tools can integrate through normal shell commands.
3. **No dotfiles dependency** — personal config is an integration layer, not a runtime requirement.
4. **XDG-friendly state** — runtime state lives under `XDG_STATE_HOME` or `~/.local/state`.
5. **Small sharp tools** — avoid turning the ecosystem into one monolith.

## License

Jamal Arcana docs and package repositories use the MIT License unless a future package explicitly says otherwise.

## Documentation

Start here:

- [`docs/index.md`](docs/index.md) — documentation navigation, including operations
- [`docs/VISION.md`](docs/VISION.md) — purpose, philosophy, and tool criteria
- [`docs/TOOLS.md`](docs/TOOLS.md) — catalog of current and future tools
- [Homebrew installation README](https://github.com/Noswad123/homebrew-arcana/blob/main/README.md#install) — distribution installation guidance; individual tool repos cover source installs
- [`docs/COMPOSITION.md`](docs/COMPOSITION.md) — how tools work together through the shell
- [`docs/GLOSSARY.md`](docs/GLOSSARY.md) — naming, worldbuilding, classifications, domains, and tone
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — ecosystem rules and package boundaries
- [`docs/WEBSITE.md`](docs/WEBSITE.md) — website integration plan

## Composition example

```bash
waystone nvim
wisp waystone nvim
```

This works because `wisp` is generic and `waystone nvim` resolves to `waystone open nvim`.

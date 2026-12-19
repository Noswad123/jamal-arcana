# Website Documentation

The personal website can be the polished public face of Jamal Arcana while this repository remains the canonical ecosystem docs source.

## Recommended roles

### Personal website

- project cards
- tool lore
- screenshots and demos
- high-level explanations
- links to package repos

### Jamal Arcana repo

- architecture decisions
- package boundary rules
- integration recipes
- release roadmap
- contributor-facing docs

### Package repos

- install instructions
- command reference
- troubleshooting
- tests and implementation details

## Suggested website project card

```json
{
  "title": "Jamal Arcana",
  "status": "Planning",
  "statusType": "in-progress",
  "description": "A fantasy-inspired ecosystem of local-first command-line tools for navigation, workflow summoning, and knowledge craft.",
  "githubUrl": "https://github.com/Noswad123/arcana",
  "techStack": ["Bash", "CLI", "Documentation"],
  "loreSlug": "jamal-arcana"
}
```

This example prepares the target repository URL; it does not establish that the rename has occurred. Keep `loreSlug` and the Jamal Arcana display name unchanged. Local `jamallin` changes prepare the new URLs and attribution but must not be deployed until the [cutover gates](operations/ecosystem-repository-rename.md) are satisfied.

## Stable website routes

Preserve the existing lore and project-query routes independently of the GitHub repository name:

```text
/lore/jamal-arcana
/projects?project=jamal-arcana
```

## Optional future routes

If the website grows project detail pages, Jamal Arcana could use:

```text
/projects/jamal-arcana
/arcana/wisp
/arcana/waystone
```

These are optional future routes, not descriptions of existing routing or replacements for the stable routes above.

## Source material

- `docs/VISION.md` can become the Jamal Arcana overview page.
- `docs/GLOSSARY.md` can power the public glossary and codex index.
- `docs/lore/canon/*.md` contains origin and cosmology source material.
- `docs/lore/*.md` contains entity lore source material.
- `docs/TOOLS.md` can power project/tool cards.
- `docs/COMPOSITION.md` can become a short tutorial.

For source verification, distinguish raw content URLs such as `https://raw.githubusercontent.com/Noswad123/arcana/HEAD/docs/lore/canon/jamal-arcana.md` (default-branch HEAD) from browser attribution links such as `https://github.com/Noswad123/arcana/blob/main/docs/lore/canon/jamal-arcana.md` (explicit `main`). Check both; a working web link does not prove raw fetching or relative image/doc link resolution works.

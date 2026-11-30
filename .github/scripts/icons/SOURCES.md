# Tool logos

Drawn into the README artwork by `theme.py` (the toolbox, the link buttons, and the glyphs on the stat cards). Each logo belongs to its owner and is used here only to name the tool.

- Most files: the [Iconify `logos` set](https://github.com/gilbarbara/logos) (CC0), fetched from `https://api.iconify.design/logos/<name>.svg`. Where the file name differs from the set's name: `mongodb.svg` is `mongodb-icon`, `typescript.svg` is `typescript-icon`, `fastapi.svg` is `fastapi-icon`, `django.svg` is `django-icon`, `spring.svg` is `spring-icon`, `mysql.svg` is `mysql-icon` (its dark blue lightened for the dark theme), `snowflake.svg` is `snowflake-icon` and `pytorch.svg` is `pytorch-icon`.
- `nextjs.svg` and `express.svg`: [Simple Icons](https://simpleicons.org/) (CC0) via Iconify (`simple-icons:nextdotjs`, `simple-icons:express`), with their fill set to black so `theme.py` recolours them for the dark theme.
- `ui/`: [Lucide](https://lucide.dev/) glyphs (ISC), from `https://api.iconify.design/lucide/<name>.svg`. The featured project tiles use `zap`, `sparkles`, `pen-tool` and `leaf`.

## Title font

The section headings (the shell commands), the name in the banner and the floating `</>` and `{ }` are outlines of [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) at weight 800 (SIL Open Font License 1.1), stored in `../titles.json` by `../make_titles.py`. The font file itself is not in this repo. The rest of the text asks for JetBrains Mono and falls back to the viewer's own monospace font.

# Edit the Neon Arcade landing

Edit [`data/profile.json`](../data/profile.json) to change the landing page. It is separate from the public profile README. Use Node.js 24.

```sh
node --test tests/pages.test.mjs
node scripts/build-pages.mjs
python3 -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Open [the local preview](http://127.0.0.1:4173/). After an edit, run the build again and refresh the browser. The generated HTML, CSS, and JavaScript go in `dist/`; edit the source files, not the output.

## What to edit

| JSON field | What it controls |
| --- | --- |
| `profile` | Name, mark, handle, role, and introduction. The two parts of `handle` are displayed together. |
| `labels` and `workflow` | Navigation, visible labels, and the wording of the workflow. |
| `skills` | Skill order, card summaries, descriptions, and grouped tool links. |
| `contacts` | Footer order, accessible link labels, and destinations. |

To add a tool, append an object to the appropriate `tools` array:

```json
{
  "name": "Example tool",
  "url": "https://example.com/tool"
}
```

Use absolute HTTPS links. An omitted tool icon uses a generic pixel-art emblem; an omitted contact icon uses the globe. Existing icons are keyed in [`site/illustrations.mjs`](../site/illustrations.mjs). Each skill needs a unique lowercase `id`; its `tone` selects one of the existing skill illustrations and accent colors.

The build validates the JSON before updating the output. If it fails, read the reported field, fix the JSON, and run it again.

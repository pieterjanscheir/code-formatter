# Code Formatter

Paste code, get it formatted. Everything runs in the browser; the code is not sent to a server.

Live: <https://code-formatter-topaz.vercel.app>

- JavaScript, TypeScript, JSON, CSS, SCSS, Less, HTML, Vue, Markdown, YAML and GraphQL, formatted with [Prettier](https://prettier.io).
- Python, with a small line-based formatter of its own (`lib/python-format.ts`): indentation, spacing and blank lines only.
- Prettier's main options: line width, tabs or spaces, semicolons, quotes, trailing commas and more.
- "Minify" removes comments and whitespace, to save tokens when pasting into an AI. It is best-effort: check the result before running it.
- Settings and recent snippets are kept in `localStorage`.

Built with Next.js 16, React 19, TypeScript and Tailwind CSS 4.

## Run

Needs Node.js 20.9 or newer and [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm dev      # http://localhost:3000
pnpm build    # production build
pnpm start    # serve the build
```

There are no environment variables and no tests.

## Structure

```
app/                            Home and about page
components/code-formatter.tsx   The editor, options and history
lib/format.ts                   Prettier setup per language
lib/python-format.ts            Python formatter
lib/minify.ts                   Minifiers per language
```

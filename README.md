# FlowLeap Docs

Documentation site for [FlowLeap](https://www.flowleap.co), built with [Mintlify](https://mintlify.com).

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview documentation locally:

```bash
npm i -g mint
```

Run the dev server:

```bash
mint dev
```

Preview at `http://localhost:3000`.

## Structure

- `docs.json` - Site configuration (navigation, colors, logos)
- `index.mdx` - Landing page
- `quickstart.mdx` - Getting started guide
- `guides/` - Core concept guides (workflows, integrations, automation)
- `api-reference/` - API documentation
- `logo/` - Brand assets (light/dark SVG logos)

## Publishing

Changes pushed to the main branch are deployed automatically via the Mintlify GitHub app.

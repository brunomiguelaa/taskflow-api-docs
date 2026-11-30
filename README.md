# TaskFlow API Documentation

Developer documentation and interactive OpenAPI reference for the **TaskFlow REST API**, built with [Mintlify](https://mintlify.com).

## Structure

- `docs.json` — Mintlify site configuration, theme, navigation, and interactive API Playground settings.
- `api-reference/openapi.yaml` — OpenAPI 3.1.0 specification powering the auto-generated API Reference.
- `introduction.mdx`, `quickstart.mdx` — Get Started guides.
- `authentication.mdx`, `concepts.mdx`, `errors.mdx`, `changelog.mdx` — Essentials and release notes.

## Local Preview

Install the Mintlify CLI and run the local preview server:

```bash
npm i -g mint
mint dev
```

Open `http://localhost:3000` in your browser to preview changes live.

## Validation

```bash
npx mint broken-links
npx mint a11y
```

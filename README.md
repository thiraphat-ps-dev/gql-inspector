# GQL Inspector

A single-file dev tool for reading GraphQL traffic copied out of browser DevTools.

**Live:** https://thiraphat-ps-dev.github.io/gql-inspector/

## What it does

- **Request** — paste a `curl` command ("Copy as cURL", bash or cmd), a `fetch()` call, a JSON body, or a raw query. JSON copied from client logs with real line breaks inside the query string (as mobile SDKs print it) is accepted too. The one-line `query` is pretty-printed with syntax colours and shown next to its `variables`. URL, operation name and headers are broken out, and secret-looking headers (`Authorization`, `Cookie`, …) are masked until you ask to see them. It also warns when the variables declared in the query and the variables actually sent do not match, and can copy the cURL back with secrets redacted.
- **Edit variables** — "Edit" on the Variables panel turns it into a JSON editor; Apply rebuilds the pasted request with the new values, ready to copy as cURL and run again. (A rebuilt cURL keeps the URL, method, headers and body; other curl flags are dropped.)
- **Response** — a collapsible JSON tree with search over keys and values, as plain text or a regular expression (highlighting, match count, Enter / Shift+Enter to step through, "only matches" filter), and a level control to open the tree one level at a time. Click a row to copy its path or value.
- **Response → TypeScript / Zod** — switch the response view to generate `interface` declarations or a Zod schema from the JSON. Types are named after `__typename` when the response has it, array items are merged into one type with optional fields, and `null` becomes a nullable union.
- **Fragments** — every `...Fragment` spread in the query is a link to its definition (with a "back" button to return), each definition shows how often it is used, and an index above the query lists all fragments and flags the ones no operation reaches and the ones that are spread but not defined.
- **Sticky scroll** — in the query and in the response tree, the opening line of every block you are inside stays stacked at the top while you scroll, as in a code editor. Click a stuck line to jump back to where that block starts.
- **Query vs response** — with a request in the Request tab and its response in the Response tab, the "vs Query" view walks the response the way the query describes it and shows, field by field, what came back with a value, what is `null`, what is an empty list, what is missing, and what was returned without being asked for. Fragments are followed, list items are tallied ("null in 3 of 40"), and clicking a row opens the tree at the first place it happens.
- **Diff** — paste two JSON responses to see what was added, removed or changed, by path. Array items can be matched by a field such as `id` instead of by position, so reordering is not reported as a change.
- **JWT** — paste a token, a `Bearer …` value, or a whole cURL command to decode its header and claims. Time claims (`exp`, `iat`, `nbf`, …) are shown in your local time with a live countdown, and the banner tells you at a glance whether the token has expired. A second token can be pasted to see which claims differ. Bearer headers in the Request tab get a "Decode JWT" shortcut. Signatures are not verified — this only decodes.
- **Share link** — the Share menu builds a link that carries the request (rebuilt with tokens and cookies removed) and, optionally, the response. The data is compressed into the part of the URL after `#`, which browsers never send to a server, so nothing is uploaded; whoever opens the link sees the same request, response and view.

## Privacy

Pasted cURL commands usually contain tokens, so the page is built to keep them on your machine:

- everything runs in the browser — there is no backend
- a Content-Security-Policy of `default-src 'none'` blocks every network request the page could make
- pasted data is never written to `localStorage` or anywhere else — only your appearance settings (theme, palette, accent colour, fonts, corners, density, text size, width, sticky scroll, pinned input) are saved, on your device

## Usage

Open the live link above, or download `index.html` and open it directly — it has no dependencies and no build step.

## License

[MIT](LICENSE)

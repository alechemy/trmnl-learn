# trmnl-learn

Fact corpus behind a private [TRMNL](https://usetrmnl.com) plugin that shows one
thing about a React Native / Expo stack per rotation on an e-ink display.

`corpus-N.json` are build artifacts — TRMNL polls them (split because a single
polling endpoint may not exceed 100 kB) and a transform picks one fact per
display. This repo exists only because TRMNL's servers need a public URL to fetch.

Facts are pinned to specific library versions and sourced from official docs and
package types. Served via GitHub Pages as `application/json`.

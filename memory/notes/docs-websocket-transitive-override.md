---
title: Docs websocket-driver resolution deliberately overrides sockjs metadata
type: dependency
scope: "docs/package*.json"
confidence: 0.99
sources: [58]
updated: 2026-12-23
---
The docs manifest deliberately overrides `websocket-driver` to `^0.8.1` for the Docusaurus → webpack-dev-server → sockjs dependency chain.
`docs/package-lock.json` resolves the driver to 0.8.3 and websocket-extensions to 0.3.0, although `node_modules/sockjs.dependencies` still records the upstream `^0.7.4` range.
That upstream metadata is not the installed driver version; inspect the resolved driver entry together with the manifest override when reviewing dependency updates.
Preserve the override while this chain retains its older upstream range; regenerate the lockfile along with intentional override changes.

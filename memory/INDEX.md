# Team memory index

_Generated; do not edit by hand. Read full notes with memory_read._

## dependency
- **Docs websocket-driver resolution deliberately overrides sockjs metadata** (`docs-websocket-transitive-override`) ["docs/package*.json"] — The docs manifest deliberately overrides `websocket-driver` 

## gotcha
- **Unordered transaction acceptance must exclude the nonce-pruning boundary** (`unordered-nonce-expiry-boundary`) ["x/auth/**"] — Unordered transactions require `timeout_timestamp > ctx.Bloc

---
"@appwrite.io/react": minor
---

Support node-appwrite 33. `createAdminClient()` no longer returns `health` and `usage`, because node-appwrite 27 removed those services. The OAuth2 callback now creates the session with `tokenId`, the parameter node-appwrite 33 uses.

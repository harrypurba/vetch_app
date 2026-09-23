## 1.7.8 (2026-09-23)

replace environment forking with base/variant environments
properly decode hex/base64 keys and ciphertexts in AES and HMAC bindings

## 1.7.6 (2026-05-22)

- Implemented core Workspace UI with split-pane layout and bottom panel.
- Added hierarchical Collection tree for organizing requests and nested folders.
- Implemented Request Builder supporting GET, POST, PUT, PATCH, DELETE, and custom methods.
- Added Environment Manager with support for variables (`{{var_name}}`).
- Implemented Environment Forking to allow isolated local overrides of shared variables.
- Added javascript scripting sandbox for Pre-request and Post-request scripts.
- Introduced `v` API object (`v.request`, `v.response`, `v.env`) for programmatic request manipulation.
- Added native cryptography bindings (`v.crypto.hash`, `v.crypto.aes`, `v.crypto.jwt`) for generating auth signatures in scripts.
- Implemented Authentication handling supporting No Auth, Bearer Token, and Inherit Auth from parent collections.
- Implemented Custom Template-based Dynamic Value generation powered by gofakeit.
- Added Smart Dates parsing engine (e.g., `{{$time:utc:add:5:days:iso}}`).
- Implemented Cloud Sync backing up database to Google Drive.
- Added automatic Request History pruning (keeps the last 50 responses per endpoint).
- Implemented Postman (v2.1) Collection import.
- Added Global Find and Replace feature across all collections and scripts.

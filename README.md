# AttuneMail for Rust

Use the asynchronous AttuneMail API client to read customers, edit email drafts, synchronize contacts and record events. The crate uses reqwest and supports native TLS and rustls.

## Install from GitHub

```sh
cargo add attunemail --git https://github.com/AttuneMailHQ/attunemail-rust.git
```

For rustls, add `--no-default-features --features rustls`. For reproducible installs, use `--rev` with a full commit SHA. Use a Tokio runtime for asynchronous calls.

## Read and edit one email

1. In AttuneMail, open a campaign draft or a workflow email draft. Choose **Edit with your AI** and copy the link. Use its final `em_` ID.
2. Create an [API configuration](src/apis/configuration.rs). Set `bearer_access_token` to the matching **Edit email content** key. Keep the key on your server. Configure the HTTP client to reject redirects.
3. Await `workspace_api::get_email` with the configuration and ID. Match `GetEmailSuccess::Status200` on the response entity, then inspect `GetEmail200ResponseData` to distinguish a linked draft from a delivery record.
4. Build an `UpdateEmailRequest` with a unique `request_id` and the latest `save_token`. Set only the fields to change and call `workspace_api::update_email`. Omit `html` for a subject edit. A body edit replaces the complete HTML.
5. Read the draft again. Retry an identical request with its original ID. After a conflict, retrieve the latest draft before editing.

Saving a draft leaves delivery and workflow publication under your control.

## Explore the client

| Task | Generated module |
| --- | --- |
| Read customers, work with drafts and manage tasks | [workspace_api](src/apis/workspace_api.rs) |
| Record customer events | [customer_events_api](src/apis/customer_events_api.rs) |
| Synchronize contacts | [contact_sync_api](src/apis/contact_sync_api.rs) |
| Use the Model Context Protocol | [mcp_api](src/apis/mcp_api.rs) |

Use a separate configuration for each permission. For unsigned customer events, use only `bearer_access_token` to avoid sending duplicate key headers. For signed requests, sign the exact bytes of the transmitted body. Check [authentication and endpoint requirements](https://www.attunemail.com/docs/api-reference).

Generated from the [public OpenAPI specification](https://www.attunemail.com/openapi.json) using OpenAPI Generator’s `rust` target. [SDK index and generator settings](https://github.com/AttuneMailHQ/attunemail-sdks).

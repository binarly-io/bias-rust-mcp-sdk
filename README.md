# bias-rust-mcp-sdk

Vendored version of [rust-mcp-sdk](https://github.com/rust-mcp-stack/rust-mcp-sdk) with modifications for BIAS.

## Changes:

- Fixed `ServerHandler` task handling method return types to match specification ([PR](https://github.com/rust-mcp-stack/rust-mcp-sdk/pull/132)).
- Added JSON schema support for `BTreeMap` and `HashMap`.

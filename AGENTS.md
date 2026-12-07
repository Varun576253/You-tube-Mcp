# Repository guide

- Keep MCP request validation, provider access, and durable state in their existing layers. Use synthetic fixtures or provider mocks for automated tests.
- Never include credentials or private user data in examples, logs, or test output. Keep live YouTube policy and account-write gates intact.
- Run the tests and `python scripts/validate_repository.py` when changing the implementation, skills, or vault. Regenerate the matrices with `python scripts/update_matrix.py` when changing requirement mappings.
- Record design decisions in `docs/adr/` with a Brain citation. Keep testing evidence in `docs/testing.md` and write significant AI-assisted session summaries in the vault.

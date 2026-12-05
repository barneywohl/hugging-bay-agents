# Signed model lock example

This example pins the Qwen2.5 0.5B Instruct Q4_K_M file by repository,
revision, exact size and SHA-256. The Ed25519 signature binds those values
to the example publisher. `publisher.jwks.json` is the public trust anchor
chosen by this repository. A downstream project should decide who it trusts
before using a lock and keep its private signing key outside GitHub Actions.

The [repository workflow](../../.github/workflows/signed-model-lock.yml)
uses the published action at a full Git commit SHA. It verifies the CLI
release signature, fetches the pinned model, and verifies the result offline.
You can do the same locally with a signed hbay 0.2.12 or newer.

```sh
hbay fetch hb.lock --dir models --keys publisher.jwks.json
hbay verify --lock hb.lock --dir models --keys publisher.jwks.json
```

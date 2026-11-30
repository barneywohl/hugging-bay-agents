# Hugging Bay

Find open-weight models, check whether their files fit your hardware, and inspect the exact file path, size, SHA-256 hash, and catalog license label. A fit estimate uses the catalog and the hardware details you provide. Only a recorded, applicable run supports a tested-run claim.

The bundled skill sends model queries, model or file identifiers, and relevant hardware specifications to Hugging Bay's hosted MCP service when you ask it to use the catalog. Catalog lookups are available without a Hugging Bay account or API key. The service processes connection and query data as described in the privacy policy. Share only the details needed for the lookup.

In Claude Code, the skill can inspect local memory and GPU capacity or check a file hash when you ask. Downloads require your request and use Hugging Bay or the artifact host identified in the download plan. Running a downloaded model requires a separate request and a runtime you already installed. The bundle contains no installation hook or background process.

This bundle connects to six public, read-only catalog tools. The download tool returns file metadata and can return a lock entry. Claude Code can save the returned entry locally when you ask.

In Claude Code 2.1.275 or later, install with `/plugin install hugging-bay --marketplace barneywohl/hugging-bay-agents#claude-plugin-v0.1.2`.

Try asking for a chat model for Apple M2 with 16 GB RAM, for details on BAAI/bge-small-en-v1.5, or to search for a small coding model. If the service reports no proven match, the skill can request an estimated fit.

[Documentation](https://huggingbay.xyz/docs/for-agents.md) · [Privacy](https://huggingbay.xyz/privacy) · [Support](https://huggingbay.xyz/contact) · [Terms](https://huggingbay.xyz/terms)

# Security guidance

- Never commit API keys, tokens, credentials, or `.env` files.
- Use `OPENAI_API_KEY` through the environment or Colab's secret mechanism; do not hard-code it in the notebook.
- Treat uploaded filings, feedback, audit logs, and generated indexes as potentially sensitive.
- Review `data/manifest.json` and generated outputs before sharing them.
- The notebook's RBAC and prompt-injection defenses are demonstrations and should be independently reviewed before production use.

If a secret is committed, revoke it immediately, remove it from repository history, and replace it with a new credential.

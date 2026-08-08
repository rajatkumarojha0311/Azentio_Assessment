# Azentio Apple Financial Data Assistant

An interactive Google Colab notebook for exploring Apple Investor Relations financial data with document ingestion, retrieval, role-based access control (RBAC), prompt-injection defenses, feedback learning, audit logging, and an optional OpenAI-powered response layer.

The notebook is designed to run end-to-end in Google Colab. It also supports a local demo mode that does not require an OpenAI API key or paid API credits.

## What is included

- `azentio_source_code.ipynb` — the complete notebook workflow.
- `requirements.txt` — Python dependencies for Colab or a local Jupyter environment.
- `data/README.md` — instructions for supplying source workbooks and annual-report PDFs.
- `understanding/README.md` — description of generated retrieval artifacts.
- `.gitignore` — excludes secrets, downloaded filings, generated state, logs, caches, and notebook checkpoints.
- `SECURITY.md` — secret-handling and data-publication guidance.
- `CONTRIBUTING.md` — lightweight contribution guidance.
- `LICENSE` — MIT license template; replace the copyright placeholder before publishing.

## Quick start in Google Colab

1. Upload this repository to GitHub.
2. Open `azentio_source_code.ipynb` in Google Colab.
3. Run the cells from top to bottom.
4. Upload the expected Apple Excel workbooks and annual-report PDFs to:

   `/content/drive/MyDrive/apple_ir_files`

5. Leave `USE_OPENAI_API = False` to use the deterministic local demo mode, or set it to `True` and provide `OPENAI_API_KEY` when you have an appropriately authorized and funded account.

The notebook can use mounted uploads first, optionally retrieve missing files from Apple/SEC sources, and create clearly labeled mock data when inputs are unavailable. Review the generated `data/manifest.json` before relying on results.

## Local Jupyter setup

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Open `azentio_source_code.ipynb` and run the cells in order. Google Drive mounting is skipped outside Colab; set `APPLE_UPLOAD_DIR` to a local directory containing the source files if you want to use local uploads.

## Roles and access behavior

The notebook demonstrates three roles:

- `CEO` — broad financial access, including restricted workforce and compensation context when present.
- `CTO` — technical and financial access, with workforce and compensation content blocked.
- `FINANCIAL_ANALYST` — financial-statement access with restricted categories and sections withheld.

These controls are an assessment/demo implementation. They are not a substitute for production identity, authorization, data governance, or legal review.

## Repository hygiene

Do not commit:

- Apple filings or other source documents unless you have confirmed redistribution rights.
- `OPENAI_API_KEY` or any other secret.
- Generated FAISS indexes, feedback stores, audit logs, manifests, or runtime state.
- Personal, confidential, or regulated data.

The included `.gitignore` excludes the generated paths, while the two README files under `data/` and `understanding/` keep the directories visible in GitHub.

## Re-running and testing

Run cells in order because later cells depend on configuration, ingestion, parsing, indexing, RBAC, feedback, and UI objects created earlier. The final health-check cell reports index availability, chunk counts, restricted-content counts, feedback entries, RBAC test results, prompt-injection test results, and the active OpenAI/local mode.

## Data sources

The notebook is configured for Apple Investor Relations filings and SEC filing archives. Confirm the source terms, rate limits, and redistribution rights that apply to your use case before publishing or redistributing downloaded documents.

## Publish the folder to GitHub

From this folder, create an empty GitHub repository first, then run:

```bash
git init
git add .
git commit -m "Add Azentio Apple financial data assistant"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin main
```

Before the first commit, replace the copyright placeholder in `LICENSE` and confirm that no source data or secrets are present.

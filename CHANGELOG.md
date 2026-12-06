# Decision log

## 2026-12-06 — Pages deployment version

- **Did:** Updated the publish step to call the Pages API with a version derived from the uploaded artifact ID. Checked success, terminal failure, timeout cancellation, and a missing deployment ID with mocked responses.
- **Options considered:** Call the Pages API in the existing workflow or dispatch a separate publish workflow. Considered student setup, permissions, retry handling, and where students see failures. Read the GitHub Pages API and workflow dispatch documentation.
- **Decision & justification:** Chose the Pages API. Justification still owed.
- **Concepts explained:** A `workflow_run` uses the default branch SHA even when it builds a module from another branch. Reusing the same Pages build version can leave the prior site live.
- **TODO:** Verify two successive live deployments against the same `main` commit in the disposable repository.

# Reference checklist: Dockerfiles and CI configs

Use this when a change touches a Dockerfile, a Compose file, or a CI config (`.github/workflows/`, `.circleci/`). Report each problem as a normal finding with file, line, severity and a suggested fix.

## Dockerfiles and Compose files

- [ ] Base image is pinned to a version tag (ideally a digest), small, and maintained.
- [ ] Multi-stage build: compilers and build tools are not in the final image.
- [ ] The container runs as a non-root `USER`.
- [ ] No secrets in `ENV`, `ARG` or copied files; `.dockerignore` excludes `.env`, `.git` and local caches.
- [ ] Dependencies install from the lockfile (for example `uv sync --frozen`) before the source is copied, so layers cache.
- [ ] Package installs use `--no-install-recommends` and clean their caches in the same layer.
- [ ] `COPY`, not `ADD`, for local files.
- [ ] Ports, health checks and `depends_on` conditions match how the app actually starts.
- [ ] Database credentials and replica settings come from environment files, not hard-coded values.

## CI configs

- [ ] Trigger: `pull_request`, not `pull_request_target`, for anything that runs code from the pull request.
- [ ] `permissions:` is set explicitly and least-privilege (for example `contents: read`, `pull-requests: write`).
- [ ] Third-party actions are pinned to a full commit SHA, with the version in a comment.
- [ ] Secrets come only from the secrets store, are never printed, and are not exposed to untrusted code.
- [ ] Untrusted input (PR title, branch name, comment body) is passed through `env:`, never interpolated into a `run:` script.
- [ ] Remote installers (`curl ... | sh`) run in the shell they need (bash vs sh), and in production pin a version or verify a checksum.
- [ ] Every step fails the job on error: no `|| true`, no swallowed exit codes.
- [ ] Jobs have a `timeout-minutes`, and duplicate runs are cancelled with `concurrency`.
- [ ] Caches are keyed on the lockfile, and tool versions match the ones the project supports.
- [ ] The workflow was run at least once: check that it actually works, not only that it looks safe.

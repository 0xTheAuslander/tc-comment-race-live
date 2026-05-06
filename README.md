# Community-TC comment race repro

This repository is for a safe self-owned validation of a Taskcluster GitHub
comment-trigger TOCTOU issue. It only runs a minimal task that checks out the
requested revision and prints the chosen SHA.

# hadolint image: lints the Dockerfiles.
# This file is never built: the scripts read the image from the FROM line below.
# It exists so that Dependabot can propose new hadolint versions (tag and digest), with the cooldown.
# Every pull request that changes it is checked by .github/workflows/verify-tools.yml: the release
# binary must be attested by the hadolint release workflow, and the binary in the image must be
# the release binary.
FROM ghcr.io/hadolint/hadolint:v2.16.1@sha256:e34c5043282e5d76212d5aff8e0cf002fb9348d6ccf19bd487b4a4675a16ff6d

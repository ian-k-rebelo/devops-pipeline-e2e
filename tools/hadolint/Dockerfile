# hadolint image: lints the Dockerfiles.
# This file is never built: the scripts read the image from the FROM line below.
# It exists so that Dependabot can propose new hadolint versions (tag and digest), with the cooldown.
# Every pull request that changes it is checked by .github/workflows/verify-tools.yml: the release
# binary must be attested by the hadolint release workflow, and the binary in the image must be
# the release binary.
FROM ghcr.io/hadolint/hadolint:v2.17.0@sha256:fcfb13bca1f605f3eb57d6afe57feb3451d1d4cbdfee1d3bdeeb3e7275b0f569

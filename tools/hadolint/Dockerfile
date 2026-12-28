# hadolint image: lints the Dockerfiles.
# This file is never built: the scripts read the image from the FROM line below.
# It exists so that Dependabot can propose new hadolint versions (tag and digest), with the cooldown.
# Every pull request that changes it is checked by .github/workflows/verify-tools.yml: the release
# binary must be attested by the hadolint release workflow, and the binary in the image must be
# the release binary.
FROM ghcr.io/hadolint/hadolint:v2.18.0@sha256:e4093683fae651e75680fc691340cc9c1b800f207c9f7a87e60d25658bd8ae57

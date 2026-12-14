# ShellCheck image: lints the shell scripts, on their own and inside the workflows (actionlint).
# This file is never built: the scripts read the image from the FROM line below.
# It exists so that Dependabot can propose new ShellCheck versions (tag and digest), with the cooldown.
# ShellCheck publishes no signatures: every pull request that changes it is checked by
# .github/workflows/verify-tools.yml, which compares the binary in the image with the binary of
# the GitHub release (two distribution channels that must agree).
FROM koalaman/shellcheck:v0.12.0@sha256:58f379f5dc85dd049c9795f66706745f7cf9c8638f5149f4a5b87c0d42de4149

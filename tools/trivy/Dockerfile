# Trivy image used by the vulnerability scans (.github/scripts/scan-trivy.sh) in the CI and the scheduled scan
# This file is never built: the CI reads the image from the FROM line below.
# It exists so that Dependabot can propose new Trivy versions (tag and digest), with the cooldown.
# Every pull request that changes it is checked by .github/workflows/verify-tools.yml:
# the image must be signed by the Trivy release workflow of the version in the tag.
FROM aquasec/trivy:0.77.0@sha256:6c905f47039ccead7e05e9c452b9a880e02d5a410d7eb6b70fa71fd9f7f54a36

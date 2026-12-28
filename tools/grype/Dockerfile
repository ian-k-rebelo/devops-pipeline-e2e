# Grype image used to scan the SBOM (.github/scripts/scan-grype.sh) in the CI and the scheduled scan
# This file is never built: the CI reads the image from the FROM line below.
# It exists so that Dependabot can propose new Grype versions (tag and digest), with the cooldown.
# nonroot variant: Grype runs without root privileges and only reads the SBOM.
# Every pull request that changes it is checked by .github/workflows/verify-tools.yml:
# the binary in the image must be the binary of the signed release of the version in the tag.
FROM anchore/grype:v0.124.0-nonroot@sha256:1f1dad752e12491125b49047ad830c58b511b9a1346111d9136e91b52ff71da2

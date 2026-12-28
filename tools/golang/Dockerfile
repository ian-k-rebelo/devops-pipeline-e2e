# Go toolchain image: builds the Go tools pinned in tools/go/go.mod (actionlint, kubeconform
# and kustomize) and tools/helm/go.mod (helm). This file is never built: the scripts read the
# image from the FROM line below.
# It exists so that Dependabot can propose new Go versions (tag and digest), with the cooldown.
# Docker Official Image, pinned by digest like the base image of the application; the Go
# toolchain checks every module against the go.sum files and the public Go checksum database.
# Every pull request that changes it is checked by .github/workflows/verify-tools.yml: the Go in
# the image must be the Go release recorded in the public Go checksum database.
FROM golang:1.27.5-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50

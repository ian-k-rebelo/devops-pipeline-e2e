# Security policy

## Supported versions

Security fixes go to `main` and to a new release. Only the latest release is supported: upgrade
to it instead of an older version.

| Version | Supported |
|---|---|
| The latest release | Yes |
| Older releases | No |

## Reporting a vulnerability

Do not open a public issue for a security problem. Report it privately, with GitHub's private
vulnerability reporting: in this repository, *Security* → *Advisories* → **Report a
vulnerability** (<https://github.com/ian-k-rebelo/devops-pipeline-e2e/security/advisories/new>).

Include, if you can:

- what is affected: a file, a workflow, or the published image (its version or digest);
- how to reproduce it, and the impact you expect;
- a fix or a mitigation, if you have one.

## What to expect

This is a personal project with one maintainer, so reports are handled on a best-effort basis,
without guaranteed response times. The usual course:

1. The report is acknowledged, and analysed in a private security advisory.
2. A fix is prepared and released.
3. The advisory is published, with a CVE when it applies, and the reporter is credited unless
   they prefer otherwise.

## Scope

- **In scope:** the code, workflows and scripts of this repository, and the published image.
- **Out of scope:** vulnerabilities in third-party software (the Python base image and its Debian
  packages, the Python libraries, the tools of the CI). Report them to their own projects. The CI
  and a daily scan already watch the image for known vulnerabilities
  ([docs/ci-security.md](docs/ci-security.md)).

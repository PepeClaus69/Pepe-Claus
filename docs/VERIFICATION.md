# Software verification standard

## Purpose

This document defines how technical claims about the PepeClaus open-source initiative are verified.

## Required evidence

Before describing a capability or release as verified, record:

- The repository and exact commit SHA.
- The supported operating systems and runtime versions actually tested.
- The exact automated test, lint, packaging, and integration checks completed.
- The workflow run URL and conclusion where CI is used.
- Release tag, published assets, and checksums where applicable.
- Known limitations, unsupported environments, and unverified claims.

## Publication standard

A successful workflow proves only that its configured checks passed against the recorded commit. It does not establish production readiness, a security audit, or compatibility with untested platforms. Distinguish planned, implemented, verified, released, and production-ready status in all public documentation.

## Reporting discrepancies

Open a GitHub issue with the affected repository path, exact commit or release, and reproducible evidence. Do not include secrets, credentials, private keys, or personal data.

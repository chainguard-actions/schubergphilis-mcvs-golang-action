<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Compute asset name' step builds ASSET_NAME from untrusted values and writes it to $GITHUB_OUTPUT without stripping newlines first. The values are inputs.release-application-name, github.ref_name, inputs.release-os, inputs.release-architecture and inputs.release-build-tags, all passed in through env vars. The offending line is: echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT. If any of these values contains a newline, it can add extra output entries. Fix: run safe=$(printf '%s' "$ASSET_NAME" | tr -d '\n\r') right before the write, then use echo "asset_name=$safe" >> "$GITHUB_OUTPUT".

Locations:

- `action.yml:517`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Compute asset name' step (shell: bash), ASSET_NAME now has newlines and carriage returns stripped before it goes to $GITHUB_OUTPUT. The write now uses the cleaned value, and $GITHUB_OUTPUT is quoted.


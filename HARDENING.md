<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Compute asset name' step builds ASSET_NAME from env vars set to workflow-controlled values (inputs.release-application-name, github.ref_name, inputs.release-os, inputs.release-architecture, inputs.release-build-tags). It then writes the value to $GITHUB_OUTPUT with `echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT` and does not strip newlines first. If a value contains a newline, it can add extra output entries. Fix: run `safe=$(printf '%s' "$ASSET_NAME" | tr -d '\n\r')` before the write and write "$safe" to "$GITHUB_OUTPUT" instead.

Locations:

- `action.yml:517`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Compute asset name' step, ASSET_NAME now has newlines stripped (printf | tr -d '\n\r') before it is written to the quoted "$GITHUB_OUTPUT".


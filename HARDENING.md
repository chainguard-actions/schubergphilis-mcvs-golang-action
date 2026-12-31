<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.6** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Compute asset name' writes ASSET_NAME to $GITHUB_OUTPUT without sanitising it first: `echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT`. ASSET_NAME is built from env vars that come from inputs.release-application-name, github.ref_name, inputs.release-os, inputs.release-architecture and inputs.release-build-tags. A value that contains a newline can add extra output keys. Fix: run the value through `printf '%s' "$ASSET_NAME" | tr -d '\n\r'` before the write, and quote "$GITHUB_OUTPUT".

Locations:

- `action.yml:517`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Compute asset name' step, ASSET_NAME now goes through printf '%s' | tr -d '\n\r' to strip newlines before it is written to "$GITHUB_OUTPUT", and the variable is now quoted.


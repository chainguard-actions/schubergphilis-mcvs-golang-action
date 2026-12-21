<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Compute asset name' writes ASSET_NAME to $GITHUB_OUTPUT without sanitizing it first. ASSET_NAME is built from untrusted values: inputs.release-application-name, github.ref_name, inputs.release-os, inputs.release-architecture and inputs.release-build-tags, all passed in through env vars. The offending line is: echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT. If any of these values contains a newline, it can inject extra output entries. Fix: safe=$(printf '%s' "$ASSET_NAME" | tr -d '\n\r'); echo "asset_name=$safe" >> "$GITHUB_OUTPUT".

Locations:

- `action.yml:517`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Compute asset name' step of action.yml, ASSET_NAME now has newline and carriage-return characters removed (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_OUTPUT, and $GITHUB_OUTPUT is now quoted. Nothing else was changed. I haven't run the action or the analysis again to confirm the finding is gone.


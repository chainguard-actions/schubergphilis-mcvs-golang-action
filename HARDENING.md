<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Compute asset name' step builds ASSET_NAME from workflow-controlled values: inputs.release-application-name, github.ref_name, inputs.release-os, inputs.release-architecture and inputs.release-build-tags, each passed in through env. It then writes the value to $GITHUB_OUTPUT with `echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT` and never runs the required `printf '%s' ... | tr -d '\n\r'` step first. A newline in any of these values can inject extra step outputs. $GITHUB_OUTPUT is also not quoted.

Locations:

- `action.yml:517`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Compute asset name' step now removes newline and carriage-return characters from ASSET_NAME (printf '%s' ... | tr -d '\n\r') before writing it to $GITHUB_OUTPUT. $GITHUB_OUTPUT is now in quotes. The asset name is the same as before for any normal value. Nothing was run to test the change.


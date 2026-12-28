<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.5** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Compute asset name' writes a value built from untrusted sources to $GITHUB_OUTPUT without the sanitization step. ASSET_NAME is put together from env vars APPLICATION_NAME (inputs.release-application-name), REF_NAME (github.ref_name), RELEASE_OS (inputs.release-os), RELEASE_ARCHITECTURE (inputs.release-architecture) and RELEASE_BUILD_TAGS (inputs.release-build-tags). It is then written with `echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT`. No `printf '%s' ... | tr -d '\n\r'` runs on the value first, and there is no random heredoc delimiter. A newline in any of these values could add extra outputs. Fix: `safe=$(printf '%s' "$ASSET_NAME" | tr -d '\n\r'); echo "asset_name=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:517`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Compute asset name' step, ASSET_NAME now has newline and carriage-return characters stripped (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_OUTPUT. The "$GITHUB_OUTPUT" path is now quoted too. No other changes.


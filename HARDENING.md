<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.14.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.14.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Compute asset name' step in action.yml builds ASSET_NAME from values that callers and workflows control: the inputs release-application-name, release-os, release-architecture and release-build-tags (passed in as the env vars APPLICATION_NAME, RELEASE_OS, RELEASE_ARCHITECTURE and RELEASE_BUILD_TAGS), plus github.ref_name (REF_NAME). It then writes the value straight to the output file with `echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT`. There is no `printf '%s' ... | tr -d '\n\r'` step before the write. A value containing a newline could therefore add extra key=value entries to the step outputs. Fix: run `safe=$(printf '%s' "$ASSET_NAME" | tr -d '\n\r')` and write `echo "asset_name=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:517`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index cd2746a..1bbb0fd 100644
--- a/action.yml
+++ b/action.yml
@@ -93,11 +93,28 @@ inputs:
 runs:
   using: "composite"
   steps:
     #
     # Install task and the golang version that has been defined in the go.mod
     # file.
     #
     - uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
       if: |
         inputs.release-dir != '' ||
         inputs.task-install == 'yes' ||
@@ -158,7 +175,7 @@ runs:
     - name: restore go modules
       id: go-cache-modules
       if: steps.go-cache.outputs.enabled == 'true'
       uses: actions/cache/restore@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       with:
         path: ${{ steps.go-cache.outputs.module-cache }}
         key: ${{ steps.go-cache.outputs.module-key }}${{ hashFiles('**/go.sum') }}
@@ -168,7 +185,7 @@ runs:
     - name: restore go build cache
       id: go-cache-build
       if: steps.go-cache.outputs.enabled == 'true'
       uses: actions/cache/restore@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       with:
         path: |
           ${{ steps.go-cache.outputs.build-cache }}
@@ -188,7 +205,7 @@ runs:
     #
     - name: restore task from cache
       id: task-cache
       uses: actions/cache/restore@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       if: |
         inputs.release-dir != '' ||
         inputs.task-install == 'yes' ||
@@ -241,7 +258,7 @@ runs:
       if: |
         steps.task-cache.outcome == 'success' &&
         steps.task-cache.outputs.cache-hit != 'true'
       uses: actions/cache/save@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       with:
         path: ~/go/bin/task
         key: ${{ steps.task-cache.outputs.cache-primary-key }}
@@ -293,7 +310,7 @@ runs:
     #
     # * Grype
     #
     - uses: anchore/scan-action@27805bf3b4e84b4a5c980df22ed233c00390a439 # v7.4.2
       if: inputs.token != '' && inputs.testing-type == 'security-grype'
       with:
         grype-version: ${{ inputs.grype-version }}
@@ -454,7 +471,7 @@ runs:
         steps.go-cache.outputs.save-modules == 'true' &&
         steps.go-cache-modules.outputs.cache-hit != 'true' &&
         !cancelled()
       uses: actions/cache/save@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       with:
         path: ${{ steps.go-cache.outputs.module-cache }}
         key: ${{ steps.go-cache-modules.outputs.cache-primary-key }}
@@ -463,7 +480,7 @@ runs:
         steps.go-cache.outputs.save == 'true' &&
         steps.go-cache-build.outputs.cache-hit != 'true' &&
         !cancelled()
       uses: actions/cache/save@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       with:
         path: |
           ${{ steps.go-cache.outputs.build-cache }}
@@ -514,7 +531,8 @@ runs:
         else
           ASSET_NAME="${ASSET_NAME_BASE}"
         fi
-        echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT
+        SAFE_ASSET_NAME=$(printf '%s' "${ASSET_NAME}" | tr -d '\n\r')
+        echo "asset_name=${SAFE_ASSET_NAME}" >> "$GITHUB_OUTPUT"
     #
     # Upload binaries to release
     #
@@ -535,7 +553,7 @@ runs:
           github.event_name == 'workflow_dispatch') &&
         startsWith(github.ref, 'refs/tags/') &&
         inputs.release-dir != ''
       uses: svenstaro/upload-release-action@29e53e917877a24fad85510ded594ab3c9ca12de # 2.11.5
       with:
         repo_token: ${{ inputs.token }}
         file: build/${{ inputs.release-type }}/${{ inputs.release-application-name }}/${{ inputs.release-architecture }}/main

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed the newline-injection problem in the 'Compute asset name' step of action.yml. The step now strips newlines and carriage returns from ASSET_NAME with printf '%s' ... | tr -d '\n\r' before writing it to "$GITHUB_OUTPUT", which is now quoted. This is the same change the previous harden made. That earlier patch also pinned uses: references to commit SHAs. Every uses: in action.yml is already pinned to the same SHAs, so it needed no further change. I haven't run the action or any tests after the edit.


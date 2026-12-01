<!-- markdownlint-disable -->

# Hardening Report: schubergphilis--mcvs-golang-action/v3.13.8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **schubergphilis--mcvs-golang-action/v3.13.8** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Compute asset name' builds ASSET_NAME from untrusted values (inputs.release-application-name, inputs.release-os, inputs.release-architecture, inputs.release-build-tags, github.ref_name, passed in through env vars). It then writes the value to $GITHUB_OUTPUT with `echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT` and never strips newlines first (printf '%s' ... | tr -d '\n\r'). A value containing a newline can add extra output entries.

Locations:

- `action.yml:386`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4e6eceb..7df1616 100644
--- a/action.yml
+++ b/action.yml
@@ -85,11 +85,28 @@ inputs:
 runs:
   using: "composite"
   steps:
     #
     # Install task and the golang version that has been defined in the go.mod
     # file.
     #
     - uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
       if: |
         inputs.release-dir != '' ||
         inputs.task-install == 'yes' ||
@@ -118,7 +135,7 @@ runs:
     #
     - name: restore task from cache
       id: task-cache
       uses: actions/cache/restore@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       if: |
         inputs.release-dir != '' ||
         inputs.task-install == 'yes' ||
@@ -171,7 +188,7 @@ runs:
       if: |
         steps.task-cache.outcome == 'success' &&
         steps.task-cache.outputs.cache-hit != 'true'
       uses: actions/cache/save@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       with:
         path: ~/go/bin/task
         key: ${{ steps.task-cache.outputs.cache-primary-key }}
@@ -223,7 +240,7 @@ runs:
     #
     # * Grype
     #
     - uses: anchore/scan-action@27805bf3b4e84b4a5c980df22ed233c00390a439 # v7.4.2
       if: inputs.token != '' && inputs.testing-type == 'security-grype'
       with:
         grype-version: ${{ inputs.grype-version }}
@@ -383,7 +400,8 @@ runs:
         else
           ASSET_NAME="${ASSET_NAME_BASE}"
         fi
-        echo "asset_name=${ASSET_NAME}" >> $GITHUB_OUTPUT
+        SAFE_ASSET_NAME=$(printf '%s' "${ASSET_NAME}" | tr -d '\n\r')
+        echo "asset_name=${SAFE_ASSET_NAME}" >> "$GITHUB_OUTPUT"
     #
     # Upload binaries to release
     #
@@ -404,7 +422,7 @@ runs:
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

I fixed the 'Compute asset name' step in action.yml. It now strips newlines and carriage returns from ASSET_NAME (printf '%s' ... | tr -d '\n\r') before writing it to $GITHUB_OUTPUT. I also quoted "$GITHUB_OUTPUT". This puts back the previous harden's security change. The rest of the previous patch changed nothing that still needs fixing: the action references in that patch are already pinned to the same full commit SHAs as before. I changed no other files and ran no tests.


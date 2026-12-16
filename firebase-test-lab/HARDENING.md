<!-- markdownlint-disable -->

# Hardening Report: FirebaseExtended--github-actions--firebase-test-lab/v1.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **FirebaseExtended--github-actions--firebase-test-lab/v1.4** was hardened automatically. 13 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that reference actions by a mutable tag instead of a full 40-character commit SHA: 'uses: google-github-actions/auth@v2' (line 69) and 'uses: google-github-actions/setup-gcloud@v1' (line 75).

Locations:

- `action.yml:69`
- `action.yml:75`

### script-injection (severity: high)

Rule (a): the ftl_test step's run: block puts expressions straight into the shell command: test_result=$(python $GITHUB_ACTION_PATH/trigger_ftl_tests.py --arg_groups="${{ inputs.arg_groups }}" --testapp_dir="${{ inputs.testapp_dir }}" --test_type="${{ inputs.test_type }}" --timeout="${{ inputs.timeout }}" --test_devices="${{ inputs.test_devices }}" --test_device_selection="${{ inputs.test_device_selection }}" --additional_flags="${{ inputs.additional_flags }}" --max_attempts="${{ inputs.max_attempts }}" --validator="${{ inputs.validator }}"). A caller-supplied input containing a double quote, $(...) or backticks runs as shell commands. Rule (b): the same step also expands ${test_result} unquoted in '[[ ! -z ${test_result} ]]', 'echo ${test_result:2}' and 'exit $(echo ${test_result:0:1})', and expands $GITHUB_ACTION_PATH unquoted.

Locations:

- `action.yml:82`
- `action.yml:86`

### github-env-injection (severity: high)

The ftl_test step runs 'echo "test_summary=$(echo ${test_result:2})" >> $GITHUB_OUTPUT'. test_result comes from a script run with the untrusted inputs.* values, and it is written to $GITHUB_OUTPUT without the printf '%s' ... | tr -d '\n\r' step and without a random heredoc delimiter. Newlines in the value could add extra output entries.

Locations:

- `action.yml:86`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.arg_groups }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.testapp_dir }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_type }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.timeout }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_devices }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_device_selection }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.additional_flags }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.max_attempts }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.validator }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:82`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/firebase-test-lab/action.yml b/firebase-test-lab/action.yml
index aae72ab..91e10ab 100644
--- a/firebase-test-lab/action.yml
+++ b/firebase-test-lab/action.yml
@@ -65,26 +65,41 @@ outputs:
 runs:
   using: 'composite'
   steps:
     # Setup GCould Env if account infomation was provided
     - uses: 'google-github-actions/auth@v2'
       if: (inputs.workload_identity_provider && inputs.service_account) || inputs.credentials_json
       with:
         credentials_json: '${{ inputs.credentials_json }}'
         workload_identity_provider: '${{ inputs.workload_identity_provider }}'
         service_account: '${{ inputs.service_account }}'
     - uses: google-github-actions/setup-gcloud@v1
       if: (inputs.workload_identity_provider && inputs.service_account) || inputs.credentials_json
       with:
         install_components: 'beta'
     - id: ftl_test
       shell: bash
+      env:
+        INPUT_ARG_GROUPS: ${{ inputs.arg_groups }}
+        INPUT_TESTAPP_DIR: ${{ inputs.testapp_dir }}
+        INPUT_TEST_TYPE: ${{ inputs.test_type }}
+        INPUT_TIMEOUT: ${{ inputs.timeout }}
+        INPUT_TEST_DEVICES: ${{ inputs.test_devices }}
+        INPUT_TEST_DEVICE_SELECTION: ${{ inputs.test_device_selection }}
+        INPUT_ADDITIONAL_FLAGS: ${{ inputs.additional_flags }}
+        INPUT_MAX_ATTEMPTS: ${{ inputs.max_attempts }}
+        INPUT_VALIDATOR: ${{ inputs.validator }}
       run: |
-        test_result=$(python $GITHUB_ACTION_PATH/trigger_ftl_tests.py --arg_groups="${{ inputs.arg_groups }}" --testapp_dir="${{ inputs.testapp_dir }}" --test_type="${{ inputs.test_type }}" --timeout="${{ inputs.timeout }}" --test_devices="${{ inputs.test_devices }}" --test_device_selection="${{ inputs.test_device_selection }}" --additional_flags="${{ inputs.additional_flags }}" --max_attempts="${{ inputs.max_attempts }}" --validator="${{ inputs.validator }}")
+        test_result=$(python "$GITHUB_ACTION_PATH/trigger_ftl_tests.py" --arg_groups="$INPUT_ARG_GROUPS" --testapp_dir="$INPUT_TESTAPP_DIR" --test_type="$INPUT_TEST_TYPE" --timeout="$INPUT_TIMEOUT" --test_devices="$INPUT_TEST_DEVICES" --test_device_selection="$INPUT_TEST_DEVICE_SELECTION" --additional_flags="$INPUT_ADDITIONAL_FLAGS" --max_attempts="$INPUT_MAX_ATTEMPTS" --validator="$INPUT_VALIDATOR")
         
         # first character in test_result is the exit code (0 or 1); the rest are the JSON format test summary.
-        if [[ ! -z ${test_result} ]]; then
-          echo "test_summary=$(echo ${test_result:2})" >> $GITHUB_OUTPUT
-          exit $(echo ${test_result:0:1})
+        if [[ -n "${test_result}" ]]; then
+          # Collapse whitespace like upstream's unquoted echo did (without globbing).
+          summary_parts=()
+          read -r -d '' -a summary_parts <<< "${test_result:2}" || true
+          summary="${summary_parts[*]}"
+          safe_summary=$(printf '%s' "$summary" | tr -d '\n\r')
+          echo "test_summary=${safe_summary}" >> "$GITHUB_OUTPUT"
+          exit "${test_result:0:1}"
         else
           exit 1
         fi

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

All the findings are fixed, all in action.yml. Nothing was run to test the changes.

- **Unpinned actions:** google-github-actions/auth@v2 is now pinned to commit c200f3691d83b41bf9bbd8638997a462592937ed and setup-gcloud@v1 to commit e30db14379863a8c79331b04a9969f4c1e225e0b. Each keeps a trailing comment naming its tag.
- **Script injection:** the nine inputs in the ftl_test step now go through the step's env: block as INPUT_* variables. The shell reads them as quoted variables, and $GITHUB_ACTION_PATH and test_result are quoted too.
- **Output injection:** newlines are removed from test_summary before it is written to $GITHUB_OUTPUT.
- **Earlier fix:** this re-applies the previous harden's patch exactly.

One small behaviour difference: upstream used an unquoted echo, which squeezed runs of spaces into one and also expanded glob characters like `*` into matching file names. The new version still squeezes the spaces but leaves glob characters as typed. JSON test summaries are unlikely to contain them, so this shouldn't matter in practice.


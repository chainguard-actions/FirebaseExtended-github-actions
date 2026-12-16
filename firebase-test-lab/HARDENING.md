<!-- markdownlint-disable -->

# Hardening Report: FirebaseExtended--github-actions--firebase-test-lab/v1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **FirebaseExtended--github-actions--firebase-test-lab/v1.5** was hardened automatically. 12 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the ftl_test step's run: block puts many GitHub expressions straight into the shell command: `test_result=$(python $GITHUB_ACTION_PATH/trigger_ftl_tests.py --arg_groups="${{ inputs.arg_groups }}" --testapp_dir="${{ inputs.testapp_dir }}" --test_type="${{ inputs.test_type }}" --timeout="${{ inputs.timeout }}" --test_devices="${{ inputs.test_devices }}" ... --additional_flags="${{ inputs.additional_flags }}" --max_attempts="${{ inputs.max_attempts }}" --validator="${{ inputs.validator }}")`. Rule (b): input-derived data is also expanded without quotes in `if [[ ! -z ${test_result} ]]`, `echo ${test_result:2}` and `exit $(echo ${test_result:0:1})`. Fix: move each input into an env: variable and double-quote every expansion.

Locations:

- `action.yml:82`
- `action.yml:86`

### github-env-injection (severity: high)

`echo "test_summary=$(echo ${test_result:2})" >> $GITHUB_OUTPUT` writes output from a command run with untrusted inputs to $GITHUB_OUTPUT. Newlines are not stripped first (no `printf '%s' ... | tr -d '\n\r'`), and no heredoc with a random delimiter is used. A value containing newlines could add extra output entries.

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
index 45e304e..1da7ba4 100644
--- a/firebase-test-lab/action.yml
+++ b/firebase-test-lab/action.yml
@@ -65,25 +65,37 @@ outputs:
 runs:
   using: 'composite'
   steps:
     # Setup GCould Env if account infomation was provided
     - uses: google-github-actions/auth@7c6bc770dae815cd3e89ee6cdf493a5fab2cc093 # v3.0.0
       if: (inputs.workload_identity_provider && inputs.service_account) || inputs.credentials_json
       with:
         credentials_json: '${{ inputs.credentials_json }}'
         workload_identity_provider: '${{ inputs.workload_identity_provider }}'
         service_account: '${{ inputs.service_account }}'
     - uses: google-github-actions/setup-gcloud@aa5489c8933f4cc7a4f7d45035b3b1440c9c10db # v3.0.1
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
         if [[ ! -z ${test_result} ]]; then
-          echo "test_summary=$(echo ${test_result:2})" >> $GITHUB_OUTPUT
+          summary=$(echo ${test_result:2})
+          safe_summary=$(printf '%s' "$summary" | tr -d '\n\r')
+          echo "test_summary=$safe_summary" >> "$GITHUB_OUTPUT"
           exit $(echo ${test_result:0:1})
         else
           exit 1

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

I fixed every finding in the ftl_test step of action.yml.

- **Script injection:** all nine inputs now go into the step's env: block as INPUT_* variables. The run: block reads them as double-quoted "$INPUT_*" values, so no ${{ }} expression is left in the shell script.
- **Quoting:** the script path and every use of test_result are now quoted, including the empty-value check and the exit code (exit "${test_result:0:1}").
- **Output injection:** the summary is put on one line before it is written to "$GITHUB_OUTPUT". I replace newlines and carriage returns with spaces rather than deleting them, because upstream's unquoted echo also turned them into spaces. That keeps the JSON summary on one line, so it can't add extra output entries.

This re-applies the previous harden's changes, with one difference: upstream's echo also squeezed runs of spaces together and expanded `*`-style patterns, and the new code does neither. Nothing was run to test this.


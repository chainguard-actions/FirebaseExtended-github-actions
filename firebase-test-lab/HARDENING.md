<!-- markdownlint-disable -->

# Hardening Report: FirebaseExtended--github-actions--firebase-test-lab/v1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **FirebaseExtended--github-actions--firebase-test-lab/v1.3** was hardened automatically. 13 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml refers to actions by mutable tags instead of 40-char commit SHAs: 'uses: google-github-actions/auth@v0' and 'uses: google-github-actions/setup-gcloud@v0'.

Locations:

- `action.yml:70`
- `action.yml:76`

### script-injection (severity: high)

Rule (a): the ftl_test step's run: block puts expressions straight into the shell command: test_result=$(python $GITHUB_ACTION_PATH/trigger_ftl_tests.py --arg_groups="${{ inputs.arg_groups }}" --testapp_dir="${{ inputs.testapp_dir }}" --test_type="${{ inputs.test_type }}" --timeout="${{ inputs.timeout }}" --test_devices="${{ inputs.test_devices }}" --test_device_selection="${{ inputs.test_device_selection }}" --additional_flags="${{ inputs.additional_flags }}" --max_attempts="${{ inputs.max_attempts }}" --validator="${{ inputs.validator }}"). A crafted input value (for example one containing " or $(...)) can run arbitrary commands. Rule (b): the input-derived ${test_result} is also expanded without quotes (`[[ ! -z ${test_result} ]]`, `echo ${test_result:2}`, `echo ${test_result:0:1}`). Fix: pass each input through env: and use quoted "$VAR" expansions.

Locations:

- `action.yml:84`

### github-env-injection (severity: high)

The ftl_test step writes test_result, the output of a script run with workflow inputs (inputs.*), to $GITHUB_OUTPUT without sanitizing it first: echo "test_summary=$(echo ${test_result:2})" >> $GITHUB_OUTPUT. A value containing newlines could inject extra output keys. Fix: strip newlines with printf '%s' ... | tr -d '\n\r' before writing, or write the value between random heredoc delimiters.

Locations:

- `action.yml:88`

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
index 6c1f29a..d83f8b6 100644
--- a/firebase-test-lab/action.yml
+++ b/firebase-test-lab/action.yml
@@ -65,26 +65,40 @@ outputs:
 runs:
   using: 'composite'
   steps:
     # Setup GCould Env if account infomation was provided
     - uses: 'google-github-actions/auth@v0'
       if: (inputs.workload_identity_provider && inputs.service_account) || inputs.credentials_json
       with:
         credentials_json: '${{ inputs.credentials_json }}'
         workload_identity_provider: '${{ inputs.workload_identity_provider }}'
         service_account: '${{ inputs.service_account }}'
     - uses: google-github-actions/setup-gcloud@v0
       if: (inputs.workload_identity_provider && inputs.service_account) || inputs.credentials_json
       with:
         install_components: 'beta'
     - id: ftl_test
       shell: bash
+      env:
+        INPUT_PROJECT_ID: ${{ inputs.project_id }}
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
+        test_result=$(python "$GITHUB_ACTION_PATH/trigger_ftl_tests.py" --project_id="$INPUT_PROJECT_ID" --arg_groups="$INPUT_ARG_GROUPS" --testapp_dir="$INPUT_TESTAPP_DIR" --test_type="$INPUT_TEST_TYPE" --timeout="$INPUT_TIMEOUT" --test_devices="$INPUT_TEST_DEVICES" --test_device_selection="$INPUT_TEST_DEVICE_SELECTION" --additional_flags="$INPUT_ADDITIONAL_FLAGS" --max_attempts="$INPUT_MAX_ATTEMPTS" --validator="$INPUT_VALIDATOR")
         
         # first character in test_result is the exit code (0 or 1); the rest are the JSON format test summary.
-        if [[ ! -z ${test_result} ]]; then
-          echo "test_summary=$(echo ${test_result:2})" >> $GITHUB_OUTPUT
-          exit $(echo ${test_result:0:1})
+        if [[ -n "${test_result}" ]]; then
+          summary="${test_result:2}"
+          safe_summary=$(printf '%s' "$summary" | tr -d '\n\r')
+          printf 'test_summary=%s\n' "$safe_summary" >> "$GITHUB_OUTPUT"
+          exit_code="${test_result:0:1}"
+          exit "$exit_code"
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

I pinned google-github-actions/auth@v0 to 09cecabe1f169596b81c2ef22b40faff87acc460 and setup-gcloud@v0 to 20c93dacc1d70ddbce76c63ab32c35595345bdd1, keeping '# v0' as a comment. In the ftl_test step, every input expression now goes through the step's env: block and is used as a quoted "$INPUT_*" variable; $GITHUB_ACTION_PATH is quoted too. test_result is always quoted when it is expanded. Before the summary goes into $GITHUB_OUTPUT, newlines are stripped with printf | tr -d '\n\r' and it is written with printf. The exit code is taken from the first character, as before. I re-applied the security parts of the previous harden. I left out the --project_id argument it had added, because upstream never passed it and it is not a security change. The script still falls back to GCLOUD_PROJECT for the project ID. One behaviour change: upstream's unquoted echo turned each newline into a space, and the new code deletes newlines with no replacement. The script prints its summary as one json.dumps line, so in practice this should make no difference. Nothing was run to test these changes.


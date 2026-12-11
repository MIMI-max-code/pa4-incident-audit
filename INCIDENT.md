## Fault 1: Invalid string value for cache_valid_time in Ansible playbook
Symptom: Running the Ansible playbook fails on the apt task because 'cache_valid_time' is set to '"one hour"'.
Cause:   apt module expects 'cache_valid_time' to be an integer number in seconds.
Fix:     Changed 'cache_valid_time: "one hour"' to 'cache_valid_time: 3600' in 'ansible/site.yml'.
Prevent: Run 'ansible-playbook --syntax-check' in CI on every pull request to catch invalid module syntax.

## Fault 2: Undefined app_folder variable in Ansible directory task
Symptom: The directory creation task in 'ansible/site.yml' fails with an undefined variable error when evaluating 'path: "{{ app_folder }}/data"'.
Cause:   'ansible/group_vars/all.yml' defines the base path variable as 'app_dir', so 'app_folder' does not exist anywhere.
Fix:     Updated 'path: "{{ app_folder }}/data"' to 'path: "{{ app_dir }}/data"' in 'ansible/site.yml'.
Prevent: Run `ansible-lint` and/or `ansible-playbook --syntax-check` in CI and keep a single documented note of variables in `group_vars/all.yml` so undefined variables are caught before deployment.

## Fault 3: Integer cast fails on decimal latency values in linkwatch.py
Symptom: 'pytest' fails with a 'ValueError' when 'linkwatch.py' parses log lines whose latency is a decimal.
Cause:   'linkwatch.py' parsed 'parts[3]' using 'int(parts[3])', which crashes on floating-point strings like '12.4'.
Fix:     Changed ''latency_ms': int(parts[3])' to ''latency_ms': float(parts[3])' in 'linkwatch.py'.
Prevent: Run 'pytest -q' automatically on every push in CI and include decimal and messy edge-case log lines in the pytest.

## Fault 4: Unsorted down list returned by summarize()
Symptom: 'pytest -q' fails when checking 'summarize()' output because the returned 'down' list is not sorted alphabetically.
Cause:   'summarize()' returned the 'down' list in raw log traversal order instead of sorting it.
Fix:     Wrapped the returned list in 'sorted(down)' inside 'summarize()' in 'linkwatch.py'.
Prevent: Keep unit tests covering unsorted multi-device inputs and block pull request merges unless 'pytest -q' passes in CI.

## Fault 5: Single string instead of YAML list for ports in compose.yaml
Symptom: Docker Compose rejects 'compose.yaml' with a validation error on the 'ports' configuration.
Cause:   'ports' was written as a string ('ports: '8822:8822''), whereas Docker Compose requires 'ports' to be a YAML list.
Fix:     Converted 'ports: '8822:8822'' into a YAML list ('- "8822:8822"') in 'compose.yaml'.
Prevent: Run 'docker compose config' validation check to the CI workflow so invalid Compose YAML syntax is caught before merge.

## Fault 6: LABEL references $SEED before ARG SEED=22 in Dockerfile
Symptom: Building the image leaves the 'org.bytown.seed' label empty ('""') even when '--build-arg SEED=22' is passed.
Cause:   Docker evaluates 'Dockerfile' instructions in a top-to-bottom fashion, and 'LABEL org.bytown.seed=$SEED' appeared above 'ARG SEED=22', leaving '$SEED' undefined on that line.
Fix:     Moved 'ARG SEED=22' above 'LABEL org.bytown.seed=$SEED' in 'Dockerfile'.
Prevent: Run 'hadolint'  and 'docker build --check' on the 'Dockerfile' in CI and verify built image labels with 'docker inspect' during the package stage.

## Fault 7: Wrong matrix variable name in GitHub Actions workflow
Symptom: The GitHub Actions 'test' job fails during Python setup because 'actions/setup-python@v6' receives an empty 'python-version' input.
Cause:   The matrix defines the key 'python-version' stating it needs 'matrix.python-version', while the step referenced '${{ matrix.python }}, which does not exist.
Fix:     Changed 'python-version: ${{ matrix.python }}' to 'python-version: ${{ matrix.python-version }}' in '.github/workflows/ci.yml'.
Prevent: Run 'actionlint' to verify in CI to ensure GitHub Actions expressions and matrix keys are all good before pushing.

## Fault 8: Pipeline configured with agent none and no stage agents in Jenkinsfile
Symptom: Jenkins immediately fails declarative pipeline validation because none of the stages have an executor assigned to run their 'sh' steps.
Cause:   The top-level 'pipeline' block specified 'agent none' while none of the 'stage' blocks defined an 'agent{}'.
Fix:     Changed 'agent none' to 'agent any' at the top of 'Jenkinsfile' so all stages run on an available Jenkins agent and share the same environment(.venv).
Prevent: Run 'jenkins-lint' before merging changes to catch syntax errors and missing 'agent' blocks early.

# Linkwatch incident audit

## Fault 1: read_log crashes on comment lines

Symptom: pytest -q failed in 4 tests with "ValueError: could not convert string to float: 'state'" when parsing the "# time device state latency_ms" header line of the log.

Cause: The docstring of read_log states "Empty lines and lines that start with # are skipped", but the loop only checked for empty lines; there was no check for comment lines, so parse_line tried to turn the word "state" into a float.

Fix: Added "if line.startswith("#"): continue" in read_log in linkwatch.py, before parse_line is called.

Prevent: Keep the code matching what the docstring promises, and test with logs that contain a real header line.

## Fault 2: average latency divided by all devices

Symptom: test_summary_of_sample failed with "assert 5.0 == 10.0" and the shipped-log test reported avg_latency_ms 23.9 instead of 26.5.

Cause: summarize divided the sum of the up devices' latencies by len(records), which includes the down devices with latency 0.0, instead of by len(up).

Fix: Changed the divisor from len(records) to len(up) in summarize in linkwatch.py.

Prevent: Add unit tests that check every field of the summary so a wrong divisor is caught immediately.

## Fault 3: to_json not sorting the keys

Symptom: test_to_json_sorts_the_keys failed: to_json({"b": 1, "a": 2}) returned '{"b": 1, "a": 2}' instead of the alphabetical order the docstring promises.

Cause: json.dumps serializes keys in insertion order by default; the sort_keys option was missing, so the code did not do what its docstring said.

Fix: Added sort_keys=True to json.dumps in to_json in linkwatch.py.

Prevent: Run the test suite before committing changes to the reporting helpers.

## Fault 4: compose.yaml used the wrong variable name

Symptom: compose.yaml sets DATAFILE=/app/data/links.log, but server.py reads os.environ.get("DATA_FILE", ...), so the exported variable is never seen by the service.

Cause: The variable name DATAFILE does not match the DATA_FILE that the code (and the Ansible template linkwatch.env.j2) expect; the container only worked because the code default happens to point at the same file.

Fix: Renamed the environment variable in compose.yaml from DATAFILE to DATA_FILE.

Prevent: Define configuration variable names in one place and use that exact spelling in every deployment file, and test with a non-default value.

## Fault 5: CI runs an image tag that is never built

Symptom: In the package job, the build step tags the image bytown-linkwatch:seed-$SEED, but the next step runs bytown-linkwatch:latest, which does not exist, so docker run fails with "Unable to find image".

Cause: The build and run steps disagree on the image tag; nothing ever creates a "latest" tag.

Fix: Changed the docker run line in .github/workflows/ci.yml to use bytown-linkwatch:seed-$SEED, matching the build step.

Prevent: Keep the tag in one CI variable used by both steps so they cannot drift apart.

## Fault 6: Ansible handler name does not match the notify

Symptom: The tasks in site.yml use "notify: Restart linkwatch", but the handler is declared as "Restart Linkwatch" with a capital L, so the notify never fires and the service is not restarted after a code or settings change.

Cause: Ansible matches handler names exactly, including case, so "Restart linkwatch" and "Restart Linkwatch" are treated as different names.

Fix: Renamed the handler in ansible/site.yml to "Restart linkwatch" to match the notify.

Prevent: Run ansible-lint, which flags handlers that no task notifies.

## Fault 7: Dockerfile label uses $SEED before it is declared

Symptom: The Dockerfile starts with "LABEL org.bytown.seed=$SEED" and only declares "ARG SEED=20" on the next line, so the label is evaluated while SEED is undefined and ends up empty in the image.

Cause: Docker evaluates instructions in order; the ARG must be declared before another instruction can use its value.

Fix: Moved "ARG SEED=20" above the LABEL line in the Dockerfile.

Prevent: Keep build-arg declarations at the top of the Dockerfile, right after FROM, and inspect the image labels after building.

## Fault 8: Jenkins test stage does not use the virtualenv

Symptom: The Install stage creates .venv and installs pytest into it, but the Test stage runs plain "pytest -q", which uses whatever pytest is on the agent PATH instead of the one just installed.

Cause: The virtualenv is created but never used; the test step ignores it.

Fix: Changed the Test stage in the Jenkinsfile to ".venv/bin/pytest -q".

Prevent: In pipelines, always call the venv's binaries directly so the install step and the test step cannot drift apart.

## Optional

R1: The seed check in optional/bytown.cfg expected "seed": 27, but linkwatch reports seed 20; changed 27 to 20.

R2: The bulk file optional/events.ndjson was missing the {"index": {"_index": "bytown-events"}} action line before event id 36; inserted it so action lines and documents alternate correctly.

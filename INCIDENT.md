##Fault 1: read_log crashes on comment lines
Symptom: pytest -q failed 4 times with lines starting with a #
Cause: Docstring of read_log states "Parse every line of a log. Empty lines and lines that start with # are skipped." but the check for lines starting with # was missing
Fix: add "if line.startswith("#"), continue check to match docstring
Prevent: Make sure code matches the function goal in the docstring, test with logs that contain what you're testing

##Fault 2: average latency divided by all devices
Symptom: test_summary_of_sample failed with assert 5.0 == 10.0 and the log test stated avg_latency_ms as 23.9 instead of 26.5
Cause: summarize divided the sum of the up devices latencies by len(records) instead of len(up), including the down devices
Fix: changed len(records) to len(up) in the summarize function
Prevent: Add unit tests for every section of the summary to catch incorrect functions

##Fault 3: to_json not sorting the keys
Sypmtom: test_to_json_sorts_the_keys fails, a and b values flipped
Cause: sort_keys option was missing, docstring was incorrect
Fix: added sort_keys=True to json.dumps in to_json in linkwatch.py
Prevent: Tests already include the expected behavior, ensure the tests are run before commiting code

##Fault 4: compose_yaml used wrong variable name
Symptom: compose file sets DATAFILE=/add/data/links.log, but server.py looks for DATA_FILE, and never finds it
Cause: variable name DATAFILE does not match expected DATA_FILE, but the default points to DATA_FILE, so the container still works
Fix: Renamed DATAFILE in compose file to DATA_FILE
Prevent: Keep variables defined in one file that's referenced everywhere to prevent spelling errors, or tests that include changing from the defaults

##Fault 5: CI runs an image tag that isn't built
Symptom: in the package job, the build tags the image bytown-linkwatch:seed-$SEED but the step after runs bytown-linkwatch:latest, which does not exist, docker run fails with unable to find image
Cause: Image tag mismatch, latest doesn't exist
Fix: changed the docker run line in ci.yml to use bytown-linkwatch:seed-$SEED, matching the build tag
Prevent: Same as fault 4, keep values as variables instead of hardcoded so states stay matched

##Fault 6: Ansible handler name not matching notify name
Symptom: all references to linkwatch in ansible templates use lowercase linkwatch, but the Restart Linkwatch uses a capital L. Service won't be restarted with code changes
Cause: Ansible is case sensitive
Fix: renamed the handler to lowercase to match the rest of the config
Prevent: define a handler name in a variable and reference it with all uses

##Fault 7: dockerfile label uses $SEED before $SEED is declared
Symptom: dockerfile starts with LABEL org.bytown.seed=$SEED, and declares $SEED on the next line, the label gets built with an undefined seed and ends up empty
Cause: Docker lines are read in order, need to have seed variable before it's used
Fix: Moved the $SEED = 20 line above the label line
Prevent: keep declarations before the labels and rest of the file after FROM, inspect labels after building

##Fault 8: Jenkins stage doesn't use virtual environment
Symptom: Jenkins install stage makes a .venv and installs pytest into it, but the test stage runs a regular pytest -q, not the fresh one just installed. 
Cause: virtualenv is made but unused, the test step ignores it
Fix: Changed test step to .venv/bin/pytest -q
Prevent: call tests directly 

##Optional
R1: the seed check in bytown.cfg expected "seed": 27, but linkwatch reports seed 20, changed 27 to 20 in bytown.cfg
R2: the events.ndjson file was missing the index line for event id 35, inserted the line to match rest of document	
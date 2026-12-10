Fault 1: read_log crashes on comment lines
Symptom: pytest -q failed 4 times with lines starting with a #
Cause: Docstring of read_log states "Parse every line of a log. Empty lines and lines that start with # are skipped." but the check for lines starting with # was missing
Fix: add "if line.startswith("#"), continue check to match docstring
Prevent: Make sure code matches the function goal in the docstring, test with logs that contain what you're testing

Fault 2: average latency divided by all devices
Symptom: test_summary_of_sample failed with assert 5.0 == 10.0 and the log test stated avg_latency_ms as 23.9 instead of 26.5
Cause: summarize divided the sum of the up devices latencies by len(records) instead of len(up), including the down devices
Fix: changed len(records) to len(up) in the summarize function
Prevent: Add unit tests for every section of the summary to catch incorrect functions

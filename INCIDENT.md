Fault 1: read_log crashes on comment lines
Symptom: pytest -q failed 4 times with lines starting with a #
Cause: Docstring of read_log states "Parse every line of a log. Empty lines and lines that start with # are skipped." but the check for lines starting with # was missing
Fix: add "if line.startswith("#"), continue check to match docstring
Prevent: Make sure code matches the function goal in the docstring, test with logs that contain what you're testing


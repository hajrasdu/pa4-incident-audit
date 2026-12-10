#PA4 - Pipeline Incident Audit

Seed: 14

##Fault 1: Incorrect device field index
Symptom: The test_parse_line test failed because it returned "up" as the device name instead of "sw-core-01".
Cause: In the parse_line() function, both the device and state fields were using index 2, when the device name should have been using index 1.

Fix: Changed parts[2] to parts[1] for the device field in linkwatch.py.

Prevent: Add tests to make sure each field is reading from the correct position in the log entry.

##Fault 2: Incorrect log line filtering
Symptom: Several tests failed with a ValueError because the program tried to convert the word state into a decimal number.

Cause: The read_log() function was not skipping comment lines, causing the header to be read as an actual log entry.

Fix: Updated the filtering condition in linkwatch.py to skip comments and empty lines before processing the log.

Prevent: Test the function with comments, empty lines and regular log entries to make sure only valid entries are processed.

##Fault 3: Incorrect Dockerfile port
Symptom: The Dockerfile exposed port 8080, but the application listens on port 8814.

Cause: The port specified in the Dockerfile did not match the application port in linkwatch.py.

Fix: Changed EXPOSE 8080 to EXPOSE 8814 in the Dockerfile.

Prevent: Make sure the port in the Dockerfile matches the port used by the application.

##Fault 4: Incorrect Docker Compose port format
Symptom: The ports section in compose.yaml was written as a single string instead of a list.

Cause: Docker Compose expects port mappings to be defined in a list format.

Fix: Updated the ports section in compose.yaml to use a YAML list containing the port mapping 8814:8814.

Prevent: Validate the Compose configuration using docker compose config before deployment.

##Fault 5: Incorrect Python matrix variable
Symptom: The Python setup step referenced a matrix variable that was not defined in the GitHub Actions workflow.

Cause: The matrix was named python-version, but the setup step was using matrix.python.

Fix: Changed matrix.python to matrix.python-version in .github/workflows/ci.yml.

Prevent: Check that variable names used throughout the workflow match their original definitions.

##Fault 6: Incorrect Jenkins pipeline stage order
Symptom: The Jenkins pipeline was building the Docker image before running the tests.

Cause: The Build image stage was placed before the Test stage, allowing an image to be built even if the code contained errors.

Fix: Moved the Test stage before the Build image stage in the Jenkinsfile.

Prevent: Make sure all tests pass before proceeding to the image build stage.

##Fault 7: Undefined Ansible directory variable
Symptom: The task responsible for creating the application directory referenced an undefined variable.

Cause: The playbook used app_folder, while the variable defined in group_vars/all.yml was named app_dir.

Fix: Changed app_folder to app_dir in ansible/site.yml.

Prevent: Check that variables used in the playbook match the variables defined in the configuration files.

##Fault 8: Incorrect Ansible handler name
Symptom: The tasks referenced a restart handler whose name did not exactly match the handler defined in the playbook.

Cause: The notify statements used a lowercase "l" in linkwatch, while the handler name used an uppercase "L".

Fix: Changed the handler name from Restart Linkwatch to Restart linkwatch in ansible/site.yml.

Prevent: Make sure handler names and notify statements match exactly, including capitalization.

##Optional
R1: The HTTP service in optional/bytown.cfg referenced bytown-web instead of bytown-web-14. I corrected the host name so the service matches the defined host.

R2: Line 19 of optional/events.ndjson used bytown-event instead of bytown-events. I corrected the index name so all events are sent to the same index.


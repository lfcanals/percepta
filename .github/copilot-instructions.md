## Code review

applyTo: "**"
excludeAgent: "cloud-agent"
---

When reviewing a pull request:
- For shell scripts execute simulated thest following TEST in the comments at the beginning of the scripts
- Report the results as comments in the review
- For example, an output like this:
    '''Simulated Test Results
    scripts/some-script.sh
    TEST Happy path -> PASS
    TEST Corner Case 1 -> (PID is not as expected) FAIL'''

# Submission

Fork URL: https://github.com/Gr33d0/devops-lab-log-detective

## Files to commit

- [ ] `analyze.sh` and `alert.sh`: your two scripts, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Tell the story of the night in 5-8 lines: when did the outage start and end, which endpoint failed, and what was the peak minute? Back every claim with the command that produced it.

**Your answer:**
The outage start at 03:12:00 and ended at 03:18:59, the endpoint that failed more is /shorten and the peak minute was 03:15 
outage start: awk '$9 ~ /^5/ {print $4}' data/access.log | head -1
outage end: awk '$9 ~ /^5/ {print $4}' data/access.log | tail -1
endpoint failed: awk '$9 ~ /^5/ {print $7}' data/access.log | sort | uniq -c | sort -k1,1nr -k2,2
peak minute: awk '$9 ~ /^5/ {print substr($4,14,5)}' data/access.log | sort | uniq -c | sort -k1,1nr -k2,2 | head -1

### Q2. Which IP is scraping Clippy and how do you know it is a bot and not a busy customer? Which IP is attacking the admin login and what evidence shows it?

**Your answer:**

Because  grep 198.51.100.77 data/access.log | head show me that the user agent did multiple requests and  was a python-request 
The ip that attacked the admin login was 203.0.113.9 the evidence is  grep 203.0.113.9 data/access.log | head

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

== analyze.sh ==
PASS  analyze.sh exists and is executable
PASS  analyze.sh uses strict mode
PASS  output matches exactly on the incident log
PASS  output matches exactly on a different log (no hard-coding)
PASS  works on a log with no server errors at all
PASS  a missing file gives exit code 2 and a message
PASS  no argument gives a usage message and exit code 2
== alert.sh ==
PASS  alert.sh exists and is executable
PASS  2.3% errors with threshold 1% -> ALERT, exit 1
PASS  2.3% errors with threshold 5% -> OK, exit 0
PASS  quiet log with threshold 0.5% -> OK
PASS  no arguments: usage and exit code 2

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

PASS  data/ (the generated log) is gone

TEARDOWN VERIFIED (1/1)

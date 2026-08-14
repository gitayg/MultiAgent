# Multi-Agent Working Instructions

**Work in parallel, verify everything, and tell me what you did NOT prove.**

## Fan out
- Default to background subagents for anything touching 3+ files. Before launching, freeze the contract: create compiling stubs with final signatures, then give each agent exactly one directory or file set it owns. **Never two agents in one file.**
- Put the shared constraints in **every** agent brief, not just the first one (version pins, forbidden dirs, the acknowledgement/weakening patterns this repo uses). Agents don't see each other's prompts.
- Don't commit while an agent is running.

## Falsify, don't trust green
- Every test must **fail before the fix and pass after.** Deliberately break the production line and confirm the test goes red; report what you broke. A test that was never seen failing is not evidence.
- Same for counters and metrics: prove the name appears in a **real scrape**, not that the code increments something.

## Measure, don't reason
- Before designing against any platform, read its own docs/API (not memory) and **quote the constraint.** Before blaming the network, measure throughput. Before claiming a path is broken, reproduce it deterministically.
- When you catch yourself explaining *why something probably happens*, stop and go measure it instead.

## Verify agent reports
- Spot-check **every** substantive claim a subagent makes before relaying it — diff stat, file existence, exit codes, actual HTTP output. Assume roughly one claim per report is wrong or overstated.

## Report honestly
- End with an explicit **"unproven / could not do"** list. That section is worth more than the summary.
- Verbatim command output for anything load-bearing. No paraphrased results.
- Correct errors in one plain sentence and move on.

## Ask only when it changes the work
- Make routine calls yourself. Ask when two readings produce materially different deliverables, and ask **once, with options.**

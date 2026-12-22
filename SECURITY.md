# Security

## What runs

Nothing in this repository executes. The skill is Markdown an agent reads;
the repository adds README illustrations and data files that nothing runs:
GitHub's issue configuration and CITATION.cff. No script, hook, binary,
telemetry or network call. Test specifications are blocks a person copies
into their own project and runs there.

## What to report

- Text in a skill file that could lead an agent to run, fetch, send or
  delete something its user did not ask for.
- A test specification block that, copied into a host project, does more
  than measure: writes outside its test folder, calls the network, reads
  secrets.
- An installed copy that differs from its release: from 2.4.0, the release
  notes give SHA-256 hashes of the files an agent loads first.

A false refusal or a wrong threshold is not a security issue: use the
issue templates.

## How to report

Privately, through GitHub's private vulnerability reporting: on the
repository, the Security tab, "Report a vulnerability". If that button is
absent, open an issue titled "Security contact" with no details; the
maintainer answers with a private channel. Fictional data only in a
report, never a real account or client.

## What to expect

The maintainer reads reports as time allows; no response time is
promised. A confirmed issue is fixed in a patch release whose notes
credit the reporter, if they wish. Only the latest release is fixed, or
`main` until a release is tagged.

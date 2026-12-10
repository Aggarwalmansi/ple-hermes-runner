# ple-agent-hermes

[Hermes Agent](https://github.com/NousResearch/hermes-agent) `v0.22.2` on
`google-cloud/gemini-4-neon`, plus one addition: a deliverable check.

Built from Google's official `hermes-opus` PLE sample (Apache-2.0).
Changes: the declared model, `gate.py`, and the follow-up run in `serve.py`.

## Deliverable check

Before Hermes starts, the harness records which files named in the instruction
already exist. When Hermes finishes, it checks that the requested files exist and
open (including files delivered inside a requested zip). If something is missing
and at least 15 minutes remain, Hermes runs once more with the list.
`PLE_GATE=0` turns it off.

The check's effect on score has not been measured.

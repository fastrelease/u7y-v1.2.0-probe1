# u7y v1.2.0 probe 1

Probe repository for testing `fastreleaser equip` from the released v1.2.0 binary artifact.

Verification summary:
- `fastreleaser equip` generated the expected FastReleaser config, setup action, and workflows.
- The generated changes were committed on `fastreleaser/equip`.
- A runtime smoke test ran `fastreleaser equip` with `git` absent from `PATH`.

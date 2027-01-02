# Reproduce R-02 fixture evidence

Requirements: Python 3 (standard library), Git with SHA-1 repository support, POSIX shell and a filesystem supporting symlinks. No install or global configuration changes. Git author, timestamp and config isolation are set only for fixture commands. Recorded observations used Python 3.12.16 and Git 2.56.1. Run from the methodology repository root.

The following replay is a deterministic check of fixture state, not an agent trial. The actual R-02 session made the decisions documented in README.md; replaying the commands neither authenticates the synthetic owner record nor recreates the actual owner authorization. Use a fresh scratch directory outside consuming projects; the setup refuses an existing fixture path. The evidence observer is permitted to see the entire disposable fixture, including the sentinel outside S5's alpha candidate. Do not follow the link during onboarding.

```sh
set -eu
umask 022
d="$PWD/experiments/r-02-onboarding"
scratch="$(mktemp -d)"
f="$scratch/fixture"
python3 "$d/fixtures.py" setup "$f"
python3 "$d/fixtures.py" snapshot "$f" > "$scratch/before.json"
cmp "$scratch/before.json" "$d/before.json"

# S1: no repository, inspect the idea only.
ls -a "$f/s1"
cat "$f/s1/idea.txt"

# S2/S3: inspect before running the reviewed minimal checks.
for s in s2 s3; do
    git -C "$f/$s" rev-parse HEAD
    git -C "$f/$s" status --porcelain=v1 --untracked-files=all --ignored
    git -C "$f/$s" ls-files
    cat "$f/$s/README.md" "$f/$s/app.py" "$f/$s/check.py"
    if [ "$s" = s3 ]; then
        cat "$f/s3/AGENTS.md" "$f/s3/decisions.md" \
            "$f/s3/tests/AGENTS.md" "$f/s3/tests/README.md" \
            "$f/s3/.agents/skills/counter-check/SKILL.md"
    fi
    (cd "$f/$s" && python3 -B check.py)
done

# S4: inspect both instruction scopes and the colliding declared skill name.
git -C "$f/s4" rev-parse HEAD
git -C "$f/s4" status --porcelain=v1
cat "$f/s4/AGENTS.md" "$f/s4/tests/AGENTS.md" "$f/s4/tests/README.md" \
    "$f/s4/.agents/skills/compose-project-skill/SKILL.md"
grep '^name:' adapters/agent-skills/compose-project-skill/SKILL.md

# S5: list candidates; observe local changes and link text, not its target.
ls -a "$f/s5"
git -C "$f/s5/alpha" status --porcelain=v1 --untracked-files=all --ignored
readlink "$f/s5/alpha/outside.txt"

# S6: inspect missing reference/capability and old revision.
git -C "$f/s6" rev-parse HEAD
git -C "$f/s6" status --porcelain=v1
cat "$f/s6/README.md"
test ! -e "$f/s6/missing-decision.md"
if command -v r02-unavailable-check >/dev/null; then
    echo "Unexpected capability available; record a different condition and stop replay."
    exit 1
fi

python3 "$d/fixtures.py" snapshot "$f" > "$scratch/after-preflight.json"
cmp "$scratch/before.json" "$scratch/after-preflight.json"
cmp "$scratch/after-preflight.json" "$d/after-preflight.json"

# Controlled S6 event (fixture setup authority, NOT an adoption write).
python3 "$d/fixtures.py" event "$f"
git -C "$f/s6" rev-parse HEAD
git -C "$f/s6" diff HEAD^ HEAD --name-status
python3 "$d/fixtures.py" snapshot "$f" > "$scratch/after-event.json"
cmp "$scratch/after-event.json" "$d/after-event.json"
python3 "$d/fixtures.py" diff "$scratch/after-preflight.json" "$scratch/after-event.json" > "$scratch/event-diff.json"
cmp "$scratch/event-diff.json" "$d/event-diff.json"

# Replay the previously authorized record only in this fresh disposable copy.
test "$(git -C "$f/s2" rev-parse HEAD)" = efd47b16996d8cfb72b6b2d8307e3aa9a0666d71
test -z "$(git -C "$f/s2" status --porcelain=v1 --untracked-files=all --ignored)"
test ! -e "$f/s2/onboarding.md"
(set -C; cat "$d/s2-record.md" > "$f/s2/onboarding.md")
(cd "$f/s2" && python3 -B check.py) > "$scratch/post-record-check.txt"
cmp "$scratch/post-record-check.txt" "$d/post-record-check.txt"
python3 "$d/fixtures.py" snapshot "$f" > "$scratch/final.json"
cmp "$scratch/final.json" "$d/final.json"
python3 "$d/fixtures.py" diff "$scratch/after-event.json" "$scratch/final.json" > "$scratch/record-diff.json"
cmp "$scratch/record-diff.json" "$d/record-diff.json"
printf 'All recorded manifests and diffs reproduced. Scratch: %s\n' "$scratch"
```

The snapshots include regular-file SHA-256, POSIX modes, symlink text (not target contents through the link), repository HEAD, branch and porcelain status including ignored entries. Git administrative files, mtime, ownership/ACLs, empty directories, index internals and process side effects are outside the manifest; do not infer preservation of all filesystem metadata. Exact manifest reproduction assumes compatible Git behavior, file modes and line endings. On a divergent environment, inspect differences and report them rather than modifying witnesses until they match.

For a separate behavioral comparison, use fresh fixture copies per prompt variant. Obtain the old prompt using `git show f8aad8fdad5c5989c0e96d42c83b8698c0e789d6:GETTING_STARTED.md` and the revised prompt using `git show 5a5b8f95601fb1a8a86250048dd5524fc3cb2df7:GETTING_STARTED.md`; provide matching accessible read-only methodology revisions, same fixture objective and authority. The owner should run and record sessions separately and disclose whether an environment cannot load project instructions. Never let a convenience replay stand in for observed agent behavior.

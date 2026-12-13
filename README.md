# palmer-venture-llc

## How changes are made

Palmer Venture LLC Research and Development (R&D) Phase 3 pilot. This section only adds guidance. It does not change any existing file or setting.

1. Start a new branch from main. Do not edit main directly.
2. Make the change on that branch and open a pull request (PR) into main.
3. Automatic checks run on the pull request. The ci-checks job and the Palmer security baseline must pass.
4. An independent reviewer reads the change and the check results.
5. Michael Palmer, the owner, decides and merges. Nobody else merges.

To undo a merged change, revert its merge commit on GitHub, or open a pull request that removes the added file. Either way should take under 15 minutes.

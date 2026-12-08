Local Zammad setup backed up from SSD 2026-12-08.

Base: upstream https://github.com/zammad/zammad.git @ 01376d45f48df057e4377518e6f7e4a0db7de624 (branch develop)
Restore: clone upstream, checkout that commit, `git apply zammad-local-changes.patch`, copy untracked/* into the repo.

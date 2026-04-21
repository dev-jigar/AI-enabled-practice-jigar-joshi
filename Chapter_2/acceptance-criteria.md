# Acceptance Criteria

1. On confirming the deletion of branches all relevant branches will be deleted on remote server.

2. Rejecting the deletion of stale branches stops future notifications for those specific branches.

3. Contributors will be notified about the deleted branches.

4. Upon removing stale references to remote branches that have been deleted on the server, Contributors need to Prune Remote-Tracking Branches by CMD: `git fetch --prune` which will updates your local repository with the latest data and removes stale references in one step.

5. We should create/delete branches quite often and if we don't delete them my branch list will become large enough to be unreadable in a few weeks

6. Following this practice slow down maintenance operations (such as repository backups) can be avoided.

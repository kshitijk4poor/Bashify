# Noreply Email Impersonation PoC

This branch demonstrates a vulnerability in GitHub's noreply email
attribution system.

## The Bug

GitHub's `ID+username@users.noreply.github.com` format resolves commit
attribution using **only the numeric user ID**, ignoring the username
portion. This means:

```
583231+kshitijk4poor@users.noreply.github.com
```

...gets attributed to **octocat** (user ID 583231), even though the
username says "kshitijk4poor".

## Commits on This Branch

Each commit below was made by the same person (kshitijk4poor), but
GitHub attributes them to different users because the numeric ID in
the noreply email was changed:

1. This README — committed by kshitijk4poor (real identity)
2. Next commit — noreply email with octocat's ID (583231)
3. Next commit — noreply email with defunkt's ID (2)

## Expected Behavior

GitHub should validate that the username portion of the noreply email
matches the account associated with the numeric ID. When they don't
match, the commit should NOT be attributed to the numeric ID's account.

# Breakdown
---

## What was the bug?

The bug was in the token refresh check.
The client allows oauth2_token to be OAuth2Token, dict, or None.
But the old condition only refreshed when the token was missing or when an OAuth2Token instance was expired.
If the token was a dict, it was not refreshed.

## Why did it happen?

The condition tied the expiration check to isinstance(token, OAuth2Token).
For dict tokens:
- the token is truthy, so it is not treated as missing
- it is not an OAuth2Token, so the expired check is skipped

So stale dict tokens were treated as valid and did not trigger refresh.

## Why does this fix solve it?

The fix adds a separate check for non-OAuth2Token values.
Now refresh runs when the token is:
- None
- dict (or any non-OAuth2Token)
- expired OAuth2Token

After refresh, the token is a valid OAuth2Token, so Authorization is set correctly.

## Realistic case / edge cases the tests still do not cover

- Expired OAuth2Token instance: expires_at in the past should refresh and return Bearer fresh-token.
- api=False path: no refresh and no Authorization header should be added, even when oauth2_token is missing.

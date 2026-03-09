# Explanation

## What was the bug?

When `oauth2Token` is a plain object (not an `OAuth2Token` instance), the client skips the token refresh and sends the request without an `Authorization` header.

## Why did it happen?

The refresh check in `httpClient.ts` looked like this:

```typescript
if (
  !this.oauth2Token ||
  (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
) {
```

A non-null object is truthy, so `!this.oauth2Token` is `false`. And `instanceof OAuth2Token` is also `false` for a plain object. Neither condition fires, so no refresh happens and no header gets set.

## Why does the fix work?

I changed the condition to:

```typescript
if (!(this.oauth2Token instanceof OAuth2Token) || this.oauth2Token.expired) {
```

Now anything that isn't an `OAuth2Token` instance (`null`, a plain object, etc.) triggers a refresh. If it is an `OAuth2Token` but expired, it still refreshes. A valid, unexpired token is left alone.

## One edge case the tests don't cover

The tests don't check what happens if `oauth2Token` is set to some other unexpected type like an array or a string. The fix handles it correctly (it would trigger a refresh), but there's no test asserting that.

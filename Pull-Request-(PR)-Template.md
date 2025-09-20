# 📦 Pull Request (PR) Template

Every PR should explain what changed and why in a clear, structured way.
```md
## 📝 Summary
Briefly explain what this PR does.

## 📚 Context
Why is this needed? Link issues/tickets (e.g., Closes #123).

## ✅ Changes
- [x] Main change 1
- [x] Main change 2
- [x] (Optional) Include screenshots / GIFs if it's UI-related

## 🔍 Testing
- [x] Manual test in local
- [x] Unit tests passing
- [x] Verified in staging/Docker

## ⚠️ Notes
Any breaking changes? migrations? new environment variables?
```

## ✅ Example PR
```md
## 📝 Summary
Adds JWT token refresh endpoint to support silent login.

## 📚 Context
Closes #42. Users were logged out every 1h; this PR fixes session persistence.

## ✅ Changes
- [x] New `/auth/refresh` endpoint
- [x] Middleware for verifying refresh tokens
- [x] Added refresh token to login response

## 🔍 Testing
- [x] Local Postman tests
- [x] Added unit tests for refresh endpoint
- [x] E2E tests passed in CI

## ⚠️ Notes
Requires `REFRESH_TOKEN_SECRET` in `.env`.
```
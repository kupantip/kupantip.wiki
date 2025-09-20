## 📌 Commit Format
```bash
<type>(<scope>): <short summary>

[optional body]

[optional footer(s)]
```

## ✅ Good Example:
```bash
feat(auth): add JWT token refresh endpoint
```

## ❌ Bad Example:
```bash
added refresh
```

## 🔑 Allowed Commit Types
| Type      | Purpose                                          |
|----------|--------------------------------------------------|
| **feat** | Adds a new feature                               |
| **fix**  | Fixes a bug                                      |
| **docs** | Documentation only                               |
| **style**| Code style/formatting only (no logic changes)    |
| **refactor** | Refactors code without adding features or fixing bugs |
| **perf** | Performance improvements                         |
| **test** | Adding/modifying tests                           |
| **build**| Build system or CI/CD pipeline changes           |
| **chore**| Maintenance tasks (deps bump, cleanup, etc.)     |

## 🏷️ Scope (Optional)

Use (<scope>) to specify the area affected — usually a module, feature, or directory name.

Examples:

- feat(auth): add password reset endpoint

- fix(user): handle null email case

- refactor(api): simplify error middleware

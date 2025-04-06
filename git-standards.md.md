# 🌿 Branch Naming Conventions

To maintain clarity and consistency across all our projects, we follow a standardized branch naming strategy. This helps everyone quickly understand the purpose of a branch and makes it easier to manage code reviews, deployments, and history tracking.

---

## 📌 General Format

```
<type>/<branch-name>
```

- `type` describes the purpose of the branch.
- `branch-name` is a short, dash-separated description of the work being done.

Examples:

```
fix/login-crash feat/user-profile-page
```


---

## 🧩 Allowed Branch Types

| Type       | Purpose                                      | Example                      |
|------------|----------------------------------------------|------------------------------|
| `feat`     | For new features or enhancements             | `feat/add-user-dashboard`    |
| `fix`      | For bug fixes or hotfixes                    | `fix/navbar-overlap-issue`   |
| `chore`    | For routine tasks and maintenance            | `chore/update-dependencies`  |
| `docs`     | For documentation changes only               | `docs/readme-typo-fix`       |
| `refactor` | For code restructuring without new features  | `refactor/user-model`        |
| `test`     | For adding or updating tests                 | `test/integration-login`     |
| `ci`       | For changes to CI/CD pipelines               | `ci/github-actions-setup`    |

---

## ✍️ Naming Tips

- Use **lowercase letters** and **dashes** (`-`) to separate words.
- Be concise but descriptive (avoid overly short or vague names).
- Start branches from the correct base branch (`main`, `develop`, etc.).

---

## 🔄 Examples in Context

Let's say you're fixing a bug where the login button doesn’t respond:

```
fix/login-button-unresponsive
```
Or you're building a new analytics page:

```
feat/analytics-dashboard
```


---

## 🛑 Avoid

- Using spaces or underscores (`_`) in branch names.
- Including ticket numbers without context.
- Creating branches without a clear purpose.

---
Have suggestions or want to extend this guide? Feel free to open a pull request or contact the wiki maintainers.
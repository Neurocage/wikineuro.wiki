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

# ✏️ Commit Message Guidelines

Writing clear and consistent commit messages helps us understand the history of changes, debug issues faster, and keep our codebase maintainable.

We follow a simplified **Conventional Commits** format to make our commit logs structured and readable.

---

## 🧱 Format

```
<type>: <short description>
```


- `type`: The category of the change (e.g., `feat`, `fix`).
- `short description`: A brief and meaningful message describing the change.

Examples:

```
feat: add user profile page fix: resolve login crash on iOS
```


---

## 🔧 Allowed Types

| Type     | Purpose                                     | Example                          |
|----------|---------------------------------------------|----------------------------------|
| `feat`   | For new features                            | `feat: implement search filter`  |
| `fix`    | For bug fixes                               | `fix: correct null pointer error`|
| `chore`  | For non-functional updates (e.g., cleanup)  | `chore: update dependencies`     |
| `docs`   | For documentation changes                   | `docs: update README with setup` |
| `refactor` | For code restructuring                    | `refactor: simplify auth flow`   |
| `test`   | For adding or updating tests                | `test: add unit tests for utils` |
| `ci`     | For CI/CD-related changes                   | `ci: add linting step to pipeline` |

> You can start with just `feat` and `fix`, and expand as needed.

---

## 💡 Writing a Good Commit Message

- Use **imperative** mood (e.g., “add feature” not “added feature”).
- Keep the message short and clear (~50 characters is ideal).
- Focus on the **what** and **why**, not the **how** (that’s what code is for).
- Avoid unnecessary words like “This commit” or “I did...”.

---

## ✅ Good Examples

```
feat: add password reset functionality 
fix: prevent duplicate user registrations 
docs: add API usage examples to README 
refactor: extract token logic to utils module
```


---

## ❌ Bad Examples

```
commit for password reset fixed it update small changes
```
# 🛡️ CodeGuardian - Code Review Agent for GitHub Copilot

🌐 **Languages:** **English** | [Português (Brasil)](README.pt-br.md)

A specialized **code review** agent for GitHub Copilot that performs detailed code analysis, checks best practices, security (OWASP), Clean Code and SOLID patterns.

## 📋 Features

- ✅ **Code Quality Analysis** — Readability, naming, responsibility
- ✅ **Security (OWASP Top 10)** — Vulnerabilities, input validation, encryption
- ✅ **Design Patterns** — SOLID, Clean Code, DRY
- ✅ **Performance** — Bottlenecks detection, N+1 queries, memory leaks
- ✅ **Error Handling** — Logging, exception handling
- ✅ **Pull Request Review** — Complete PR analysis
- ✅ **Branch Review** — Analyzes multiple committed files

---

## 🚀 Installation

### Step 1: Open VS Code
Make sure you have GitHub Copilot installed and activated.

### Step 2: Install the Plugin via Command Palette
1. Press **`Ctrl + Shift + P`** to open the Command Palette
2. Type: **`Chat: Install plugin from source`**
3. Select the option that appears

### Step 3: Enter the Repository URL
Paste the following URL in the requested field:
```
https://github.com/Daniel-iel/CodeGuardian.git
```

### Step 4: Wait for Installation
VS Code will download and install the agent. You'll see a confirmation message when complete.

### ✅ Ready!
The **Code Reviewer** agent is now available in GitHub Copilot Chat.

---

## ❌ Uninstallation

If you want to remove CodeGuardian from your VS Code, follow these steps:

### Step 1: Open the Plugins Menu
1. Press **`Ctrl + Shift + P`** to open the Command Palette
2. Type: **`Chat: plugins`**
3. Select the option that appears

### Step 2: Locate CodeGuardian
In the list of installed plugins, search for **"Code Reviewer Agent"** or **"code-reviewer"**.

### Step 3: Uninstall
1. Click the **gear icon** ⚙️ next to the plugin
2. Select the **"Uninstall"** option
3. Confirm the uninstallation when prompted

### ✅ Done!
The plugin has been successfully removed from your VS Code.

---

## 💬 Usage - Prompt Examples

### 1️⃣ Review a Single File

```
@CodeReviewer Do a complete code review of the file src/services/userService.ts
```

### 2️⃣ Review a Code Snippet

```
@CodeReviewer Review this code for best practices and security:

```typescript
function getUserData(userId) {
  const query = "SELECT * FROM users WHERE id = " + userId;
  const result = db.execute(query);
  return result;
}
```
```

### 3️⃣ Review a Pull Request

```
@CodeReviewer Do a code review of the PR that adds authentication. Check:
- Security (OWASP)
- Code patterns
- Error handling
```

### 4️⃣ **Review Files Committed on a Branch (Recommended)**

```
@CodeReviewer Do a code review of all files committed on the 'feature/auth' branch compared to 'main'. 
Analyze:
- Quality and readability
- Security (OWASP Top 10)
- SOLID and Clean Code patterns
- Performance
- Error handling
```

**Or more simply:**

```
@CodeReviewer Review the files from the feature/new-module branch. What are the main security or design issues?
```

### 5️⃣ Security-Focused Review

```
@CodeReviewer Does this code have security vulnerabilities?

```javascript
app.get('/user/:id', (req, res) => {
  const userId = req.params.id;
  const user = db.query(`SELECT * FROM users WHERE id = ${userId}`);
  res.json(user);
});
```
```

### 6️⃣ Performance-Focused Review

```
@CodeReviewer Analyze this code and identify performance issues:

```javascript
async function getAllUserPosts(userId) {
  const user = await db.query('SELECT * FROM users WHERE id = ?', [userId]);
  const posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [userId]);
  
  for (let post of posts) {
    post.comments = await db.query('SELECT * FROM comments WHERE post_id = ?', [post.id]);
  }
  
  return { user, posts };
}
```
```

---

## 🔍 What Code Reviewer Analyzes

### Security (OWASP Top 10)
- ❌ SQL Injection, Command Injection
- ❌ Hardcoded secrets and credentials
- ❌ Inadequate access control
- ❌ Authentication failures
- ❌ Security misconfigurations

### Code Quality
- ❌ Single responsibility principle (SRP)
- ❌ Code duplication (DRY)
- ❌ Descriptive naming
- ❌ Functions too long
- ❌ Design patterns

### Performance
- ⏱️ N+1 queries
- ⏱️ Unnecessary nested loops
- ⏱️ Memory leaks
- ⏱️ Expensive synchronous operations

### Error Handling
- 🚨 Proper error handling
- 🚨 Error messages exposing sensitive data
- 🚨 Appropriate logging

---

## 📊 Feedback Structure

The agent provides structured feedback in:

```
✅ Positive Points
⚠️  Suggestions for Improvement
🚨 Critical Issues (blockers)
📊 Metrics and Summary
```

---

## 🛠️ Requirements

- **GitHub Copilot** installed and activated
- **VS Code** 1.90.0 or higher
- Internet connection

---

## 📝 License

This project is maintained by [Daniel-iel](https://github.com/Daniel-iel).

---

## 🤝 Support

Found a bug or have suggestions? [Open an issue](https://github.com/Daniel-iel/CodeGuardian/issues) on the repository.

---

**Built to improve code quality through specialized code reviews.** 🚀

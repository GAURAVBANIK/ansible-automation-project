# Ansible Automation Project 🚀

## 📌 Overview

This project demonstrates a practical **Ansible automation workflow** that prepares Linux servers by:

* Updating critical security packages
* Checking for Docker installation
* Automatically installing Docker if missing

The goal was to move from **manual server setup → idempotent automated infrastructure**, following real DevOps practices.

---

## 🎯 What This Playbook Does

✅ Updates **OpenSSL** and **OpenSSH** packages
✅ Verifies whether Docker is installed
✅ Installs Docker automatically if not present
✅ Uses conditional logic (`when`) for smart execution
✅ Maintains idempotency (safe to run multiple times)

---

## 🧠 Key Concepts Used

* Ansible playbooks
* `apt` module
* `command` module
* `register` variables
* Conditional execution (`when`)
* Error handling with `ignore_errors`
* Remote host automation

---

## ⚙️ Project Structure

```
.
├── inventory.ini
└── main.yml
```

* **inventory.ini** → target servers
* **main.yml** → automation playbook

---

## 🚧 Issues Faced & Lessons Learned

### 1️⃣ YAML Indentation Errors

**Problem:**
Initial runs failed because of improper YAML indentation, causing:

```
'item' is undefined
```

**Fix:**
Ensured consistent spacing and correct alignment of `loop` with the task.

**Industry Insight:**
YAML is whitespace-sensitive. Even a single misplaced space can break production pipelines.

---

### 2️⃣ Incorrect Package Name

**Problem:**
Used `openssh`, which is not a valid Debian/Ubuntu package.

**Fix:**
Replaced with:

```
openssh-server
```

**Industry Insight:**
Automation is only as good as the underlying package knowledge. Always verify package names with:

```
apt search <package>
```

---

### 3️⃣ Command Failure When Docker Was Missing

**Problem:**
The Docker check task failed when Docker was not installed.

**Fix:**
Used:

```yaml
ignore_errors: yes
```

and captured output using `register`.

**Industry Insight:**
In real infrastructure, checks often fail by design. Automation must handle expected failures gracefully.

---

### 4️⃣ Conditional Installation Logic

**What I Implemented:**

* Check Docker
* Register result
* Install only if missing

```yaml
when: output.failed
```

**Industry Value:**
This pattern is widely used in:

* configuration management
* self-healing infrastructure
* immutable deployments

---

### 5️⃣ Git Branch Confusion (main vs master)

**Problem:**
Code was pushed to `master` while GitHub default branch was `main`, making the repo appear empty.

**Fix:**
Identified branch mismatch and corrected workflow.

**Industry Insight:**
Understanding Git branch strategy is critical for CI/CD pipelines and team collaboration.

---

## 🚀 Why This Matters in Industry

This project reflects real DevOps responsibilities:

* Reducing manual server work
* Ensuring repeatable environments
* Handling partial failures safely
* Writing idempotent automation
* Preparing infrastructure for container workloads

These patterns are directly applicable to:

* cloud provisioning
* CI/CD pipelines
* infrastructure as code (IaC)
* production server bootstrapping

---

## 🔮 Possible Improvements

* Add Docker service enable/start
* Use Ansible roles for modularity
* Add handlers and notifications
* Integrate with CI pipeline
* Support multiple Linux distributions

---

## 🧑‍💻 Author

**Gaurav Banik**
Aspiring DevOps Engineer | Learning in Public 🚀

---

⭐ If you found this useful, consider starring the repo!


---

# ⚡ Using `act` to Run GitHub Actions Locally

`act` lets you run GitHub Actions workflows on your local machine in Docker containers.
This guide shows how to **test any repo’s CI/CD pipeline locally**, including secret handling.

---

## Part 1. Run Workflows with `act` (for any project)

### 1. Prepare Secrets

If your workflows use `secrets.*`, create a `.secrets` file in your project root:

```ini
MY_SECRET=supersecret123
ANOTHER_TOKEN=xyz987
```

👉 Add `.secrets` to `.gitignore` so it never gets committed.

### 2. Run Workflows

* **List available jobs and workflows:**

  ```bash
  act -l
  ```

* **Run the `push` workflow:**

  ```bash
  act push --secret-file .secrets
  ```

* **Run the `pull_request` workflow:**

  ```bash
  act pull_request --secret-file .secrets
  ```

* **Run a specific job only:**

  ```bash
  act -j test --secret-file .secrets
  ```

### 3. Best Practices for Secrets

* Don’t echo secrets directly in logs.
* Instead, use them safely:

  ```yaml
  - name: Use secret safely
    run: |
      echo "Secret length: ${#MY_SECRET}"
      echo "$MY_SECRET" | sha256sum | cut -c1-8
  ```

### 4. Useful Flags

* **Verbose logs:** `-v`
* **Force architecture (M1/M2 Macs):**

  ```bash
  act --container-architecture linux/amd64
  ```
* **Dry run (no containers):**

  ```bash
  act -n
  ```

---

## Part 2. Install `act` Locally

### 1. Prerequisites

* [Docker Desktop](https://www.docker.com/products/docker-desktop/) running
* [Homebrew](https://brew.sh/) (macOS)

### 2. Install `act`

* **Via Homebrew (recommended):**

  ```bash
  brew install act
  ```

* **Or from source:**

  ```bash
  git clone https://github.com/nektos/act.git
  cd act
  make install   # or: go install ./...
  ```

### 3. First Run

When you first run `act`, it asks which image to use for `ubuntu-latest`:

* **Large (~75GB):** Full GitHub runner environment (slow, heavy).
* **Medium (~500MB):** Good balance, works for most projects.
* **Micro (<200MB):** Only NodeJS, usually too limited.

👉 Choose **Medium** unless you need full parity.

### 4. Configure Defaults

Create `~/.actrc` to avoid retyping flags:

```ini
# Use Medium image for ubuntu-latest
-P ubuntu-latest=catthehacker/ubuntu:act-latest

# Force x86 emulation on Apple Silicon
--container-architecture linux/amd64

# Disable version check messages
--disable-version-check
```

---

## ✅ Example: Run a CI Workflow Locally

```bash
# In your project repo
act push --secret-file .secrets
```

Output:

```
Hello from workflow!
Secret length: 18
cb9d100f
✅ Tests passed!
Job succeeded
```

---

## 🚀 Summary

* Use `act` to **simulate GitHub Actions locally** with Docker.
* Store secrets in `.secrets` (never commit them).
* Choose **Medium image** for most cases.
* On Apple Silicon, set `--container-architecture linux/amd64`.

This workflow ensures you can debug CI/CD pipelines locally before pushing to GitHub.

---

## 🛠️ General Hint: Linting Workflows

Yes, you can lint locally:

* Install **actionlint** (Go-based linter for GitHub Actions):

  ```bash
  brew install actionlint
  ```

* Run:

  ```bash
  actionlint
  ```

It will validate `.github/workflows/*.yml` against GitHub’s schema.
This is the best way to catch YAML issues before pushing.

---

## 🔄 Dependabot

This repo uses **Dependabot** to keep GitHub Actions up to date.
The config file is stored at `.github/dependabot.yml` (outside the `workflows` folder).
Dependabot runs weekly and will automatically open PRs to bump action versions (e.g., `actions/checkout`).
This helps ensure workflows stay secure and aligned with the latest GitHub releases.

Example config:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/" # location of your workflows
    schedule:
      interval: "weekly"
```

---

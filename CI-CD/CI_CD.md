# CI/CD: Auto Build & Push to Docker Hub

With this set up, you just **edit → git push**. GitHub then builds your image, tests it and pushes it to Docker Hub for you. On any computer, you get the new version with one command.

---

## Core Concept

| Word | Meaning |
| :--- | :--- |
| **CI** (Continuous Integration) | Every change is **built and tested** automatically. |
| **CD** (Continuous Delivery) | If the test passes, the image is **pushed** to Docker Hub automatically. |
| **GitHub Actions** | GitHub's free robot that runs the steps in `.github/workflows/*.yml`. |
| **Workflow** | A YAML file: *when* to run (trigger) + *what* to do (steps). |
| **Secret** | A password stored safely in GitHub, never written in your code. |

**The flow:**

```
You edit init.sql
      │  git push
      ▼
GitHub Actions ──► build image ──► test it ──► push to Docker Hub
                                     │
                              test fails? ❌ stop, nothing pushed
      ▼
Your laptop / server:  docker compose pull && docker compose up -d
```

---

## 1. Project Structure

```
postgre-docker/
├── .github/
│   └── workflows/
│       └── docker.yml      ← the CI/CD robot
├── Dockerfile
├── init.sql
├── docker-compose.yml
├── .gitignore
├── README.md
└── CICD.md
```

**`.gitignore`** keeps backups and local files out of GitHub:

```
backup*.sql
all_backup*.sql
.env
```

---

## 2. One-Time Setup

### 2.1 Create a Docker Hub access token

GitHub should log in with a token, not your real password.

1. Go to **hub.docker.com** → your avatar → **Account settings** → **Personal access tokens**.
2. Click **Generate new token**, name it `github-actions`, and choose **Read & Write** access.
3. **Copy the token now.** You only see it once.

### 2.2 Put your code on GitHub

```bash
cd ~/ITC-I4/postgre-docker
git init
git add .
git commit -m "Postgres image with CI/CD"
git branch -M main
```

Create an **empty** repo on GitHub (e.g. `postgre-docker`), then:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/postgre-docker.git
git push -u origin main
```

> With the GitHub CLI you can do it in one line instead: `gh repo create postgre-docker --private --source=. --push`

### 2.3 Add the secrets to GitHub

Repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:

| Name | Value |
| :--- | :--- |
| `DOCKERHUB_USERNAME` | `jingpophai` |
| `DOCKERHUB_TOKEN` | the token from 2.1 |

Or with the GitHub CLI:

```bash
gh secret set DOCKERHUB_USERNAME --body "jingpophai"
gh secret set DOCKERHUB_TOKEN        # paste the token when asked
```

The setup is done. ✅

---

## 3. The Workflow File Explained

`.github/workflows/docker.yml` has two parts.

**When it runs (`on:`)**

| Trigger | What happens |
| :--- | :--- |
| Push to `main` that changes `Dockerfile`, `init.sql` or the workflow | Build → test → push `latest` |
| Push a git tag like `v2` | Build → test → push `v2` |
| Pull request to `main` | Build → test only (no push) |
| **Run workflow** button on GitHub | Run it manually |

Editing only `README.md` or `CICD.md` does **not** trigger a build.

**What it does (`steps:`)**

1. **Checkout:** downloads your code onto GitHub's machine.
2. **Build for testing:** builds the image locally.
3. **Test:** starts the container and checks that the `students` table exists and has rows. If not, the job stops ❌ and nothing broken reaches Docker Hub.
4. **Make tags:** decides the image names.
5. **Log in** to Docker Hub using the secrets.
6. **Build and push.**

**Image tags you get on Docker Hub**

| You do | Tags pushed |
| :--- | :--- |
| `git push` to main | `latest`, `sha-a1b2c3d` |
| `git tag v2 && git push origin v2` | `v2`, `sha-a1b2c3d` |

`sha-…` is the commit ID, so you can always go back to an exact version.

> If you rename your user or database in the `Dockerfile`, also update `-U jingpo -d mydb` in the test step.

---

## 4. Daily Use

### Make a change

```bash
# 1. edit init.sql (e.g. add a new table)
# 2. send it
git add .
git commit -m "Add teachers table"
git push
```

Watch it run in **GitHub → Actions** tab, or in the terminal:

```bash
gh run watch
```

### Release a version

```bash
git tag v2
git push origin v2
```

### Get the new image on your laptop

```bash
docker compose pull
docker compose up -d
```

> Want a fixed version instead of `latest`? In `docker-compose.yml` use `image: jingpophai/my-postgres:v2`.

---

## 5. ⚠️ Important: init.sql and Existing Data

`init.sql` only runs when the database volume is **empty**. So after pulling a new image:

| Situation | What to do |
| :--- | :--- |
| Practice / test data only | Start fresh: `docker compose down -v` then `docker compose up -d` ⚠️ deletes data |
| Keep your data | Run the new SQL yourself: `docker exec -i my-postgres psql -U jingpo -d mydb < new_change.sql` |
| Not sure | Back up first: `docker exec my-postgres pg_dump -U jingpo mydb > backup.sql` |

---

## 6. Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Workflow didn't start | You only changed files not listed in `paths:`. Use the **Run workflow** button, or check the branch is `main`. |
| `unauthorized: incorrect username or password` | Wrong secret. Make a new Docker Hub token and update `DOCKERHUB_TOKEN`. |
| `denied: requested access to the resource is denied` | The token needs **Read & Write**, and `DOCKERHUB_USERNAME` must be your exact Docker Hub name. |
| Test step failed | Open the failed run → read the `docker logs` output. Usually a SQL error in `init.sql`. |
| `invalid reference format` | `DOCKERHUB_USERNAME` secret is missing or empty. |
| Laptop still has the old version | Run `docker compose pull` before `up -d`. |

---

## 7. Command Summary

```bash
# Every change
git add . && git commit -m "message" && git push

# New version
git tag v3 && git push origin v3

# Check the robot
gh run list
gh run watch

# Update your laptop
docker compose pull && docker compose up -d
```

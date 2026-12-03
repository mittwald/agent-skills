# Playbook: CLI Deploy (Local)

**Goal**: Deploy the application from the user's local machine using `mw zerodeploy run` (from the `zerodeploy` CLI plugin, see `01-provision-target.md`) to validate the build before setting up automation.

**Prerequisite**: The target project was explicitly confirmed by the user in `01-provision-target.md`. Do not continue without that confirmation.

---

## Pre-flight Checks

### 1. Verify working directory

Ensure the user is in the project root directory (where the main application code is):

```bash
pwd
ls -la
```

Look for indicators of a web project:

- `package.json` (Node.js)
- `requirements.txt` or `pyproject.toml` (Python)
- `composer.json` (PHP)
- `go.mod` (Go)
- Source code files

### 2. Check for existing Dockerfile

Check if a Dockerfile exists:

```bash
ls -la Dockerfile docker-compose.yml
```

**If a Dockerfile exists**:

- It is used as-is and Railpack is skipped
- Note the first `EXPOSE` port and the port the app listens on. The ingress targets the first `EXPOSE` port, and `PORT` is set to it in the container. Only if the app ignores `PORT` and listens on a fixed, different port, pass `--env PORT=<listen port>` (see [Port handling](#port-handling))
- Don't delete a Dockerfile up front. Only consider deleting it if the **build** fails because of it (see `references/pitfalls.md`)

### 3. Choose names (don't rely on the defaults)

`--uri-prefix`, `--service-name` and `--image-name` decide whether a deploy **updates** an existing deployment or creates a **new** one next to it. So first find out whether this app is already deployed in the target project.

#### 3a. Look for an existing deployment of this app

List what runs in the target project (you may already have this from `01-provision-target.md`, Step 3c):

- `mittwald_container_list` / `mw container list --project-id <id>`: service names and their images
- `mittwald_domain_virtualhost_list` / `mw domain virtualhost list --project-id <id>`: hostnames and the container each one targets

A service belongs to this app if, for example, its name or image name matches the app's name (see 3b), or a hostname named after the app targets it. Earlier deploys may also have used the defaults of the plugin (the directory name, see 3b) or of the former `mw experimental deploy` command in older CLI versions (`app-<project-id>`, `app-image`, `webapp`).

**If you find a previous deployment of this app**, reuse its values, even if they don't match the naming scheme below:

| Flag | Take it from |
|---|---|
| `--service-name` | The existing service's name |
| `--image-name` | The image name of that service, without registry host and tag (`registry.p-xxxxxx.project.space/my-app:latest` → `my-app`) |
| `--uri-prefix` | The `*.<short-id>.project.space` hostname targeting that service, without the suffix (`my-app.p-xxxxxx.project.space` → `my-app`) |

Picking new names instead would leave the old service and hostname running next to the new deployment.

**If the match is not clear** (several candidates, or a service you can't attribute to this app), show the user what you found and ask. Don't guess, since a wrong guess replaces someone else's service.

**If no `*.project.space` hostname targets the service** (e.g. only a custom domain), ask the user which `--uri-prefix` to use. The deploy always creates or reuses a `<uri-prefix>.<short-id>.project.space` hostname.

#### 3b. Otherwise: derive names for a first deployment

Derive **one** name from the application and use it for all three naming flags:

- Source, in this order: `name` in `package.json` / `pyproject.toml` / `composer.json`, the Go module's last path segment, else the directory name
- Normalize: lowercase, only `a-z`, `0-9` and `-` (e.g. `@acme/Works_On_My_Machine` → `works-on-my-machine`)

| Flag | Plugin default | Risk of the default |
|---|---|---|
| `--service-name` | Current directory name (lowercased, other characters replaced by `-`) | A generic directory name (`app`, `frontend`, `src`) replaces an existing service of that name; a checkout in a differently named directory creates a second deployment |
| `--uri-prefix` | The service name | If `<service-name>.<short-id>.project.space` already exists in the project, the plugin prints `Pointed existing domain … to the service` and **points that hostname at your container** |
| `--image-name` | The service name | Overwrites any image of that name in the project registry |

Make sure the derived name isn't already used by a different workload in the project (service name or hostname, from the lists in 3a).

---

## Deploy

### Command

```bash
mw zerodeploy run \
  --project-id p-xxxxxx \
  --uri-prefix my-app \
  --service-name my-app \
  --image-name my-app
```

Add `--env PORT=<port>` only when the app listens on a fixed port that differs from the Dockerfile's first `EXPOSE` port, or from `80` for Railpack builds (see next section).

The domain flags `--uri-prefix`, `--domain` and `--no-domain` are mutually exclusive: `--domain <hostname>` makes the service available at that full hostname instead of the generated `<uri-prefix>.<short-id>.project.space` domain (the hostname must be usable in the project, e.g. a subdomain of a domain the project owns), and `--no-domain` deploys without creating or changing any domain. The image tag defaults to `latest`; `--image-tag <tag>` builds and pushes the image under another tag. The tag alone does not make a separate deployment: with the same `--service-name`, the existing service is updated to the new image. A second, independent deployment of the same directory (e.g. for a feature branch) needs its own names for all three naming flags (e.g. `--service-name my-app-feature --uri-prefix my-app-feature --image-name my-app-feature`); reusing `--uri-prefix` would point the existing hostname at the new service.

### Port handling

`mw zerodeploy run` decides the ports like this:

- **Ingress target port**: `--env PORT` if given, else the first `EXPOSE` port of the Dockerfile, else `80` (always `80` for Railpack builds without `--env PORT`)
- **Container environment**: `PORT` is set to that same port unless you pass `--env PORT=...`. This overrides an `ENV PORT=...` in the Dockerfile

So an app that reads `PORT` always listens where the ingress points. A mismatch (→ **502**) only happens when the app ignores `PORT` and listens on a hardcoded port; pass `--env PORT=<that port>` then. Details: `references/port-configuration.md`.

The former `mw experimental deploy` command (e.g. in CLI 1.25.0) always set `PORT=80` instead. Existing deployments made with it may still show that mismatch; redeploying with `mw zerodeploy run` and the same names fixes it.

### Running the command

- **Don't pipe the output** through `tail`, `head` or `grep`. The user then sees nothing until the command exits and will assume it hangs
- **Don't add `--wait`**. `mw zerodeploy run` accepts the flag but ignores it; the command always waits until the service runs and the domain is ready (timeout: `--wait-timeout`, default 600s)
- **Tell the user what to expect**: build and push of a small app take seconds. The first deploy to a **new hostname** also waits for the TLS certificate, which is usually the longest step. Redeploys to an existing hostname skip that wait

### Expected output (interactive terminal)

```
  ✅ Pushing docker image .... done
  💡 Pushed image registry.p-kpbj8e.project.space/my-app:latest to registry
  ✅ Deploying .... done
  💡 Created stack "my-app"
  💡 Service my-app is now running
  ✅ Setting up domain .... done
  💡 Created domain my-app.p-kpbj8e.project.space

  ┌──────────────────────────────────────────────────────────────────────────────┐
  │  SUCCESS                                                                     │
  │  Container 313b5da8-2899-41f4-bac9-02881969a59c was successfully deployed    │
  └──────────────────────────────────────────────────────────────────────────────┘

```

The URL is `https://<uri-prefix>.<short-id>.project.space`; you already know it from the flags.

### Expected output (non-interactive shell, e.g. agent tool calls)

Without a TTY the CLI prints one line per step and ends with:

```
Completed: Process completed successfully

Summary: [Complex content]
```

`[Complex content]` is a rendering bug of the CLI's plain-text renderer, not an error. Exit code `0` plus `Completed: Process completed successfully` means success.

If you see `Pointed existing domain … to the service` on a **first** deploy, the hostname already existed in the project and now points at the new container. Stop and tell the user.

### Poll the app

The domain is ready when the command returns, but the app may still be starting. Poll it in a short loop until the **app** answers.

**Which path**: use `/` unless you found a health endpoint in the app's code (e.g. a route like `/health`, `/healthz` or `/up`). Don't guess one.

**When to stop**: any response that comes from the app counts, including `404`, `401` or a redirect (an API-only app may not serve `/` at all). Only `000` (no connection) and `502`/`503`/`504` (proxy can't reach the app yet) mean "not ready":

```bash
URL=https://my-app.p-xxxxxx.project.space/
for i in $(seq 1 12); do
  code=$(curl -s -o /dev/null -w '%{http_code}' "$URL")
  echo "attempt $i: $code"
  case "$code" in 000|502|503|504) sleep 5 ;; *) break ;; esac
done
```

- A `503` during the first seconds is normal
- A persistent `502` means the proxy can't reach the app: a port mismatch, a crashed app, an app bound to `localhost`, … → `04-troubleshoot-deployment.md`
- Whether the response is the *right* one (e.g. `200` with the expected content) is checked in `05-verify.md`

---

## Deployment with Environment Variables

### Option A: Pass via command line

For a few variables:

```bash
mw zerodeploy run \
  --project-id p-xxxxxx \
  --uri-prefix my-app --service-name my-app --image-name my-app \
  --env APP_ENV=production \
  --env API_KEY=sk-xxxxxx
```

### Option B: Use an environment file

For many variables, create a `.env` file (do NOT commit to git):

**.env**:

```
APP_ENV=production
DATABASE_URL=mysql://user:pass@host/db
API_KEY=sk-xxxxxx
APP_SECRET=secret-value
```

Then deploy:

```bash
mw zerodeploy run \
  --project-id p-xxxxxx \
  --uri-prefix my-app --service-name my-app --image-name my-app \
  --env-file .env
```

**Security reminder**: Add `.env` to `.gitignore`! See `references/secrets-management.md`.

---

## Redeploying

Run the same command again with the **same** `--service-name`, `--image-name` and `--uri-prefix`. In a new session, recover them from the project as described in Step 3a:

- The existing service is updated with the new image and environment (in the stack it is in) and then recreated. It keeps its ID; no second service is left behind
- The existing domain is retargeted to the service (`Pointed existing domain … to the service` is expected here)

A different `--service-name` creates an additional service next to the old one.

---

## Parsing Output

### Success indicators

- Exit code: `0`
- Message: "Container XYZ was successfully deployed" (TTY) or "Completed: Process completed successfully" (non-TTY)

### Failure indicators

- Exit code: non-zero
- `ERROR: Process failed: …` or error messages in output
- Build failed / Push failed / Deployment failed

### Harmless warnings

- `WARNING! Using --password via the CLI is insecure.` comes from the CLI's internal `docker login` call. Ignore it

---

## Common Deployment Errors

### "Build failed: missing dependencies"

- Application requires system packages not in base image
- Python: missing `gcc`, `python-dev`
- Node: missing `build-essential` for native modules
- Try once more, but if persistent → escalate

### "Dockerfile exists but build failed"

- Faulty Dockerfile (often AI-generated)
- **Solution**: Delete the Dockerfile and retry to use Railpack
- See `references/pitfalls.md` for details

### Deploy succeeds, URL returns 502

- The build worked, so don't touch the Dockerfile
- Possible causes include a port mismatch (e.g. an app listening on a hardcoded port, or the `PORT=80` override of an old `mw experimental deploy` deployment described above), a crashed or crash-looping app, an app listening on `localhost`, or a hostname pointing at the wrong container
- Triage with container status, logs and the virtualhost list as described in `04-troubleshoot-deployment.md`

---

## Next Steps

### If deployment succeeds

1. **Note the deployment URL and service name**
2. **Proceed to** `05-verify.md` to test the deployment
3. After verification, proceed to `03-setup-github-action.md` for automation

### If deployment fails

1. **Check error message** in terminal output
2. **Load** `04-troubleshoot-deployment.md` for guidance
3. **Check** `references/pitfalls.md` for the 3 critical gotchas
4. If stuck after 2-3 attempts, load `references/when-to-escalate.md`

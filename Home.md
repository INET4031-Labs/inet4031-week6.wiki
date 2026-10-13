# Week 6 Lab: GitHub Actions and Observability with Prometheus

## What you'll be able to do after this lab

- Explain what continuous integration is, and write a GitHub Actions workflow that runs OpenTofu's checks on every pull request
- Read a failing check, find the cause in its log, and fix it
- Explain why a workflow runs with a read-only token, and why its actions are pinned to a commit
- Install Helm, and explain the difference between a chart, a values file, and a release
- Install Prometheus on your k3s cluster with one Helm command and a short values file
- Explain what Prometheus collects and how it collects it, and ask it questions with PromQL
- Watch your own app through Prometheus, and see a change you made with OpenTofu show up in the metrics

Last week every check depended on you remembering to run it, and the only way to see what your cluster was doing was to ask `kubectl` at the moment you thought of it. This week fixes both. A GitHub Actions workflow runs the checks on every pull request without anyone asking, and Prometheus records what the cluster is doing so you can ask about it afterward. Prometheus goes in as a deliberately small configuration, because your VM has little memory to spare.

The two halves do not depend on each other. Parts 1 to 4 are the workflow, Parts 5 to 8 are monitoring, and Parts 9 and 10 commit your work.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **Continuous integration (CI)** | Running automated checks every time code changes, so a mistake is caught before it is merged instead of after. |
| **GitHub Actions** | GitHub's built-in system for running CI. It runs a workflow when something happens in your repository, such as a pull request being opened. |
| **Workflow** | A YAML file in `.github/workflows/` that says when to run and what to do. |
| **Runner** | The machine GitHub starts to run a workflow. It is a fresh Ubuntu VM every time, and it is thrown away afterward. |
| **Check** | The pass or fail result of a workflow, shown on the pull request. |
| **Pinning** | Referring to an action by an exact commit instead of a movable tag like `v7`, so the code you run cannot change underneath you. |
| **Helm** | A package manager for Kubernetes. It installs a whole set of related objects with one command. |
| **Chart** | A Helm package: templates for Kubernetes objects, plus default settings for them. |
| **Values** | The settings you override when you install a chart. Anything you do not set keeps the chart's default. |
| **Release** | One installed copy of a chart, with a name you choose. You can upgrade or uninstall it as a unit. |
| **Metric** | A named number that Prometheus records over time, such as how much memory a container uses, along with labels like the pod's name. |
| **Prometheus** | A system that collects metrics by visiting your systems on a schedule, and stores them so you can ask about them later. |
| **Scrape** | One visit by Prometheus to a target to read its current metrics. |
| **Target** | One thing Prometheus scrapes. Each target gets an `up` metric: `1` if the last scrape worked, `0` if it did not. |
| **Exporter** | A small program that makes a system's numbers readable by Prometheus. `node-exporter` does this for the VM, and `kube-state-metrics` does it for Kubernetes objects. |
| **PromQL** | Prometheus's query language, used to ask for metrics. |

---

## Before You Begin

Pick up where Week 5 left off. SSH or reconnect through VS Code, then confirm last week's stack is still running:

```
kubectl get pods
```

`web` and `db` should both be `Running`. If not, run `tofu apply` from `week-5/` to bring them back.

Prometheus goes in small, but your VM has limited memory, so check there is room for it:

```
free -h
df -h /
```

You want roughly 1 GB or more under `available` in the memory line, and 3 GB or more free on the disk. Also look at the `Swap` line: if `used` is already large before you install anything, the VM is short of memory and Prometheus will only make it slower. If the disk is short, `docker image prune` is the usual fix. If memory is short, close anything else you have running in the VM.

Create a new Google Doc for Week 6, same as previous weeks.

> **Discussion Q1:** Last week you ran `tofu fmt` and `tofu validate` by hand. Describe one realistic situation where that process would fail, even though everyone on the team means well.

---

## Part 1: Why Automate the Checks

Continuous integration means a machine runs your checks every time the code changes, so catching a mistake does not depend on anyone remembering to look. GitHub Actions is the version built into GitHub. You describe what to run in a workflow file, and GitHub starts a fresh Ubuntu machine called a runner, runs the steps, and reports a pass or fail on the pull request.

There are two things to understand before writing one.

**The runner is not your VM.** It is a brand new machine on the internet. It can read your repository, but it cannot reach the k3s cluster inside your VM, and it should not be handed your passwords. That is why this workflow only runs checks that need nothing but the files in your repository: `tofu fmt`, `tofu init`, and `tofu validate`. (`init` also downloads the provider from the internet, which needs no credentials.) None of them need a cluster, and none of them need `terraform.tfvars`, which never leaves your VM anyway.

**The workflow is code that runs on a machine you do not own.** Everything it uses, including other people's actions, runs with whatever access the workflow was given. Part 3 shows how to keep that access small.

> **Discussion Q2:** The workflow checks formatting and validity, but it does not run `tofu plan` or `tofu apply`. Name two things that would have to change before CI could safely run `apply` against your cluster.

---

## Part 2: Get Ready to Push a Workflow

Two small things have to be right before the workflow will work.

### Step 1: Give `gh` permission to push workflow files

GitHub treats workflow files as especially sensitive, because they run code. A token is not allowed to create or change anything under `.github/workflows/` unless it was granted a specific permission called the `workflow` scope. The `gh auth login` you did in Week 3 does not request it, so a push containing a workflow file would be rejected. Add it:

```
gh auth refresh -h github.com -s workflow
```

`gh` shows a one-time code and a URL, the same flow as Week 3. Your VM has no browser, so open the URL on your own computer, enter the code, and approve it. Then check:

```
gh auth status
```

The line starting `Token scopes:` should now include `workflow`.

**Take a screenshot of `gh auth status` showing the `workflow` scope, and add it to your Google Doc.**

### Step 2: Record the provider checksums for GitHub's machines

`tofu init` wrote `week-5/.terraform.lock.hcl` last week. By default it only records checksums for the kind of computer you ran it on. If your VM is `arm64` (common on Apple Silicon) and GitHub's runner is `amd64`, the runner has nothing to verify its download against. Record both:

```
cd ~/inet4031-<your-username>/week-5
tofu providers lock -platform=linux_amd64 -platform=linux_arm64
cd ..
```

This takes about a minute, because OpenTofu downloads the provider package for each platform to compute its checksum. The file may or may not change, depending on what was already recorded, and both outcomes are fine.

---

## Part 3: Write the Workflow

You create this file yourself. First make sure it lands in the right place. These commands run from your repo root, and they create the folder and an empty file, so there is no doubt about where it is:

```
cd ~/inet4031-<your-username>
mkdir -p .github/workflows
touch .github/workflows/opentofu-checks.yml
```

Open `.github/workflows/opentofu-checks.yml` in VS Code (`code .github/workflows/opentofu-checks.yml` from the VS Code terminal, or File, Open File), paste in the following, and save. Paste it rather than typing it, because YAML cares about every space of indentation.

```yaml
name: OpenTofu checks

on:
  pull_request:
    paths:
      - "week-5/**"
      - ".github/workflows/opentofu-checks.yml"

permissions:
  contents: read

jobs:
  check:
    name: fmt and validate
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: week-5
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Install OpenTofu
        uses: opentofu/setup-opentofu@a1320f892987e89d278cc92dc5adc984fb93aca4 # v2.0.2
        with:
          tofu_version: 1.12.5
          tofu_wrapper: false

      - name: Check formatting
        run: tofu fmt -check -diff

      - name: Initialize
        run: tofu init -input=false

      - name: Validate
        run: tofu validate
```

Confirm the file is where it should be and has the right content:

```
ls -la .github/workflows/
cat .github/workflows/opentofu-checks.yml
```

What each part does:

- **`on: pull_request` with `paths`.** The workflow runs when a pull request changes something under `week-5/`, or changes the workflow file itself. A pull request that only touches other folders does not trigger it.
- **`permissions: contents: read`.** Every workflow run gets an automatic token. This line limits it to reading the repository. Without it the token can usually write too, which a format check has no reason to do.
- **`runs-on: ubuntu-latest`** is the fresh machine GitHub starts for the job.
- **`defaults: run: working-directory: week-5`** makes every `run` step execute inside `week-5/`, where the `.tf` files are.
- **`actions/checkout`** copies your repository onto the runner. `persist-credentials: false` stops it from leaving the token on disk for later steps to find.
- **`opentofu/setup-opentofu`** installs the `tofu` command. `tofu_version: 1.12.5` makes every run use the same version, and `tofu_wrapper: false` skips an extra layer that rewrites the command's output, which this workflow does not need.
- **The last three steps** are the checks. `tofu fmt -check -diff` fails and prints a diff if any file is not formatted. `tofu init` downloads the provider. `tofu validate` checks the configuration against the provider's schema.
- **The long hexadecimal strings** after `@` are the exact commits of the two actions. The comment at the end of each line says which release that commit is.

> **Discussion Q3:** Why does the workflow reference each action by a 40-character commit instead of a readable tag like `@v7`? What does pinning cost you?

---

## Part 4: Watch It Run, Then Break It

### Step 1: Open a pull request with the workflow

```
cd ~/inet4031-<your-username>
git checkout -b add-tofu-checks
git add .github/workflows/opentofu-checks.yml week-5/.terraform.lock.hcl
git status
```

`git add` should print nothing. `git status` should list one or two files under `Changes to be committed`: the workflow, and the lock file if Part 2 Step 2 changed it. Then:

```
git commit -m "ci: run opentofu fmt and validate on pull requests"
git push origin add-tofu-checks
gh pr create --fill
```

Now watch the checks. The first run can take a few seconds to register, so if you see `no checks reported on the 'add-tofu-checks' branch`, wait ten seconds and run it again:

```
gh pr checks --watch
```

It should finish with the `fmt and validate` check passing. This pull request is also the first time the workflow runs, because the workflow file is part of the change.

**Take a screenshot of the passing check, from `gh pr checks` or from the pull request page in your browser, and add it to your Google Doc.**

> **⚠️ If no check ever appears,** open the Actions tab of your repository on GitHub. A broken workflow file shows up there as `Invalid workflow file`, with the line number. Almost always the cause is indentation lost in the paste, so compare your file to the one above.
>
> **If the check fails at `Initialize`,** the runner could not verify the provider download against your lock file. Go back to Part 2 Step 2 and make sure you ran the `tofu providers lock` command and committed the lock file.

Merge it:

```
gh pr merge --merge --delete-branch
git checkout master
git pull origin master
```

### Step 2: Break it on purpose

A check you have only seen pass proves little. Add a file that should fail the formatting check:

```
git checkout -b test-failing-check
printf 'locals {\n    example   =   "formatting test"\n}\n' > week-5/format-test.tf
cat week-5/format-test.tf
```

You should see a three-line file with extra spaces in it. It is valid configuration, it is just not in the standard format. Commit it and open a pull request:

```
git add week-5/format-test.tf
git commit -m "test: add a badly formatted file"
git push origin test-failing-check
gh pr create --fill
gh pr checks --watch
```

This time the check should fail. To find out why, look at the log of the failed step. First get the run's ID, then read the failed part:

```
gh run list --branch test-failing-check --limit 1 --json databaseId --jq '.[0].databaseId'
gh run view <run-id> --log-failed
```

You can also open the pull request in your browser and follow the `Details` link next to the failed check. The log shows the diff that `tofu fmt -check -diff` printed, with a `-` line and a `+` line, which is exactly what to change.

**Take a screenshot of the failed check, with the diff visible in its log, and add it to your Google Doc.**

> **Why a new file, and not a change to an existing one?** The workflow only runs for pull requests that change something under `week-5/`, and GitHub decides that from the pull request's overall difference from `master`, not from its latest commit. If you broke an existing file and then fixed it, the two commits would cancel out, the pull request would end up changing nothing, and the workflow would not run again. You would see `no checks reported` instead of a green check. Adding a new file means the pull request still has a real change after the fix.

### Step 3: Fix it and watch it go green

Do not edit the file by hand. Let the tool fix it, then push:

```
cd week-5
tofu fmt
cd ..
git diff
git add week-5/format-test.tf
git commit -m "fix: restore standard formatting"
git push origin test-failing-check
gh pr checks --watch
```

`tofu fmt` prints the name of the file it changed, and `git diff` shows the extra spaces going away. The check should now pass. If `gh pr checks` says `no checks reported`, the new run has not registered yet, so wait a few seconds and run it again.

**Take a screenshot of the same pull request with the check passing, and add it to your Google Doc.**

This test file does not belong in your repository. Close the pull request without merging it, and delete the branch:

```
git checkout master
gh pr close test-failing-check --delete-branch
```

> **Discussion Q4:** A failing check turned the pull request red, but you could still have clicked merge. What would have to change for a failing check to actually block the merge, and who would normally decide that?

---

## Part 5: Meet Helm

Now the second half. Kubernetes objects are verbose, and installing a real monitoring system means a pile of them: Deployments, Services, ConfigMaps, and the permissions that let it read what is happening in the cluster. You could write them all out, the way you did for two services in Week 5. Helm exists so you do not have to.

Helm has three ideas, and all of Part 6 is built from them:

- A **chart** is the package: templates for all the objects, plus default settings.
- **Values** are your overrides. You give Helm a small file saying what differs from the defaults.
- A **release** is one installed copy of a chart. You name it, and Helm can upgrade or remove it as one unit.

### Step 1: Install Helm

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
rm get_helm.sh
```

The script detects your VM's architecture, downloads Helm, checks its checksum, and puts it in `/usr/local/bin` (it will use `sudo` to do that, so it may ask for your password). As with last week's installer, `less get_helm.sh` before running it is a good habit.

```
helm version
```

You should see a version starting with `v4`.

### Step 2: Find the chart and see its size

A chart repository is just a web server with an index of charts. Add the one that publishes the Prometheus chart, and ask it for the version this lab uses:

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/prometheus --version 29.35.0
```

The search should list one result at chart version `29.35.0`. The lab pins that version so everyone installs exactly the same thing. This repository publishes new chart versions often, and an unpinned install would give different students different software.

Now look at how much the chart lets you configure:

```
helm show values prometheus-community/prometheus --version 29.35.0 | wc -l
```

That prints the number of lines in the chart's default settings, which is over twelve hundred. You are about to override nine of them.

The same repository also publishes a much larger chart, `kube-prometheus-stack`, which adds Grafana, an operator, and dozens of ready-made dashboards. It needs far more memory than these VMs can spare, so this lab uses the plain `prometheus` chart. Choosing a chart that fits the hardware is part of the job.

> **Discussion Q5:** Your values file will be about thirty lines, many of them comments, and the chart's defaults run past twelve hundred. What do you gain from keeping your changes in a small values file instead of editing the chart's own files, and what do you take on when you later move to a newer chart version?

---

## Part 6: Install Prometheus

The chart installs Prometheus itself, which collects and stores metrics and answers questions about them, plus two helpers that feed it. Between them you get four sources of data:

- **The kubelet's `cadvisor`** reports CPU and memory use for every container on the VM.
- **`kube-state-metrics`** reports the state of Kubernetes objects, such as how many replicas a Deployment has.
- **`node-exporter`** reports on the VM itself: CPU, memory, disk, and network.
- **Prometheus** also scrapes itself.

### Step 1: Write the values file

You create this file yourself. From your repo root, make the folder and the empty file, so it lands in the right place:

```
cd ~/inet4031-<your-username>
mkdir -p week-6
touch week-6/prometheus-values.yaml
```

Open `week-6/prometheus-values.yaml` in VS Code, paste in the following, and save:

```yaml
# Settings for a lean Prometheus on a small single-node k3s VM.
# Anything not listed here keeps the chart's default.

# Alertmanager sends notifications and the pushgateway accepts pushed metrics.
# Nobody is on call for a lab VM, and nothing in this lab pushes metrics.
alertmanager:
  enabled: false
prometheus-pushgateway:
  enabled: false

server:
  # Two days of history is plenty for a lab. With no volume, the history is
  # lost whenever the pod restarts.
  retention: 2d
  persistentVolume:
    enabled: false
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      memory: 512Mi

# These two jobs scrape the API server and the kubelet's own metrics. They
# produce a lot of series that nothing in this lab reads. Container CPU and
# memory come from a different job, which stays on.
scrapeConfigs:
  kubernetes-api-servers:
    enabled: false
  kubernetes-nodes:
    enabled: false
```

Check it:

```
cat week-6/prometheus-values.yaml
```

Why each choice was made:

- **Alertmanager and the pushgateway are off.** Alertmanager sends notifications, and nobody is on call for a lab VM. The pushgateway accepts metrics that short-lived jobs push to it, and nothing here does that.
- **Retention is two days, and there is no volume.** Without a volume the chart gives Prometheus temporary storage, so its history disappears whenever its pod restarts. That is fine for a lab and would not be fine for a real system.
- **Memory is capped.** A request tells Kubernetes how much to set aside, and a limit is the ceiling. A container that goes over its memory limit is killed and restarted, instead of starving everything else on the VM. This is the gap Weeks 4 and 5 pointed out for your own Deployments.
- **Two scrape jobs are off.** One scrapes the API server and the other scrapes the kubelet's own metrics. They produce a lot of series that nothing in this lab reads. The job that collects container CPU and memory is a different one, and it stays on.
- **Everything else keeps its default,** including a one-minute scrape interval. Prometheus visits each target once a minute, so what you see can be up to a minute old.

### Step 2: Install it

From your repo root, since the path to the values file is relative to it:

```
cd ~/inet4031-<your-username>
helm install prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  --create-namespace \
  --values week-6/prometheus-values.yaml
```

`prometheus` is the release name you chose, and the Services it creates start with it. `--namespace monitoring --create-namespace` puts everything in its own namespace, so it stays separate from your app in `default`.

This chart has no setup jobs to wait for, so the command returns within a few seconds and prints `STATUS: deployed`. Check what Helm says it installed:

```
helm list --namespace monitoring
```

**Take a screenshot of `helm list --namespace monitoring`, and add it to your Google Doc.**

### Step 3: Wait for the pods

`deployed` only means Helm submitted the objects to Kubernetes. The pods are still starting, and on a small VM the images alone can take a minute or two to download:

```
kubectl get pods --namespace monitoring
```

Run it every half minute or so. You are waiting for three pods: the Prometheus server, `kube-state-metrics`, and `node-exporter`. The server pod has two containers, the server and a small helper that reloads its configuration, so it should show `2/2`. The other two should show `1/1`. All three should be `Running`.

**Take a screenshot of `kubectl get pods --namespace monitoring` with everything `Running`, and add it to your Google Doc.**

> **Discussion Q6:** `helm install` reported `deployed` while the pods were still downloading images. What does `deployed` mean to Helm, and what would you check to know the stack is actually working?

> **⚠️ If pods stay `Pending` or `ContainerCreating` for more than five minutes,** run `kubectl describe pod <pod-name> --namespace monitoring` and read the `Events` at the bottom. `Insufficient memory` means the VM is too small for what else is running. `OOMKilled`, or a `RESTARTS` count that keeps rising, means the memory limit in your values file is too low for your VM. To start over, run `helm uninstall prometheus --namespace monitoring` and then the install again. If `helm install` fails with `cannot re-use a name that is still in use`, that uninstall is the fix.

### Step 4: See what it costs

```
kubectl top pods --namespace monitoring
free -h
```

`kubectl top` shows the CPU and memory each pod is using right now. Compare the server's memory to the 512Mi limit you set, and look at how much `available` memory the VM has left.

---

## Part 7: Ask Prometheus Questions

Prometheus answers questions over an HTTP API. You will use a small script of your own to send a question and print the answer, and port-forward to reach Prometheus from inside the VM.

### Step 1: Write the helper script

From your repo root, make the empty file and mark it executable:

```
cd ~/inet4031-<your-username>
touch week-6/pq.sh
chmod +x week-6/pq.sh
```

Open `week-6/pq.sh` in VS Code, paste in the following, and save:

```bash
#!/usr/bin/env bash
# Run one PromQL query against Prometheus and print one line per result.
# Usage: ./week-6/pq.sh 'up'
# Needs the port-forward from Part 7 to be running.

url="${PROM_URL:-http://localhost:9090}"

if [ "$#" -ne 1 ]; then
  echo "Usage: $0 'promql expression'" >&2
  exit 2
fi

if ! response=$(curl -s "$url/api/v1/query" --data-urlencode "query=$1"); then
  echo "Could not reach Prometheus at $url. Is the port-forward running?" >&2
  exit 1
fi

printf '%s' "$response" | python3 -c '
import json, sys
try:
    r = json.load(sys.stdin)
except ValueError:
    sys.exit("That did not look like an answer from Prometheus.")
if r.get("status") != "success":
    sys.exit("Prometheus said: " + str(r.get("error", "unknown error")))
data = r["data"]
if data["resultType"] != "vector":
    print(data["result"])
    sys.exit(0)
if not data["result"]:
    print("(no results)")
for s in data["result"]:
    labels = " ".join(k + "=" + v for k, v in s["metric"].items() if k != "__name__")
    print(labels or "(no labels)", "->", s["value"][1])
'
```

Check it:

```
ls -l week-6/pq.sh
```

The line should start with `-rwxr-xr-x`, and the `x` characters mean it can run. The script sends one PromQL expression to Prometheus and prints one line for each result: the labels first, then an arrow, then the value.

### Step 2: Open a path to Prometheus

In a **terminal of its own** (the VS Code terminal panel's `+` button opens one), run:

```
kubectl port-forward --namespace monitoring service/prometheus-server 9090:80
```

You should see `Forwarding from 127.0.0.1:9090 -> 9090`. This is the same kind of port-forward you used for the app, with two differences. There is no `--address 0.0.0.0`, because nothing outside the VM needs to reach Prometheus, and Prometheus has no login, so keeping it on the VM's own loopback address means only programs inside the VM can ask it questions. And `9090:80` uses the **Service's** port 80 on the right, as in Week 4, which the Service passes on to the container's 9090. It stays in the foreground, so leave it running.

### Step 3: Ask your first question

In another terminal, from your repo root:

```
cd ~/inet4031-<your-username>
./week-6/pq.sh 'up'
```

`up` is a metric Prometheus makes up for every target it scrapes: `1` means the last scrape worked, `0` means it could not reach the target. You should see one line per target. Expect a `prometheus` job, a `kubernetes-nodes-cadvisor` job, and several `kubernetes-service-endpoints` lines for things like `kube-state-metrics` and `node-exporter`. A target can take a minute or two to appear after the install, so if you see `(no results)`, wait and run it again.

**Take a screenshot of the output of `./week-6/pq.sh 'up'`, and add it to your Google Doc.**

> **Discussion Q7:** The `up` output has no lines for the API server or the kubelet, because you switched those scrape jobs off. What question about your cluster can you no longer answer because of that?

> **⚠️ If the script says `Could not reach Prometheus`,** the port-forward from Step 2 is not running. If it says `That did not look like an answer from Prometheus`, something other than Prometheus is answering on port 9090.

---

## Part 8: Watch Your App

Now use it. Every command in this Part runs from your repo root unless it says otherwise, with the port-forward from Part 7 still running in its own terminal.

### Step 1: Ask about your app

Three questions, one for each kind of data:

```
./week-6/pq.sh 'sum by (deployment) (kube_deployment_status_replicas{namespace="default"})'
```

How many replicas each of your Deployments has right now, from `kube-state-metrics`. `web` and `db` should both be `1`.

```
./week-6/pq.sh 'sum by (pod) (container_memory_working_set_bytes{namespace="default", container!=""}) / 1024 / 1024'
```

Memory in use per pod, in MiB, from `cadvisor`. The `container!=""` part leaves out the row that totals the whole pod, so each container is counted once.

```
./week-6/pq.sh 'sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="default", container!=""}[3m]))'
```

CPU in use per pod, in cores. The CPU number is a counter that only ever goes up, so `rate(...[3m])` turns it into "how fast it grew over the last three minutes," which is the CPU actually in use. The window is three minutes because Prometheus only visits once a minute, and a rate needs several visits to work from. If the last two queries show `(no results)`, Prometheus has not collected enough yet, so wait a couple of minutes and try again.

**Take a screenshot of the memory query's output, showing your `web` and `db` pods, and add it to your Google Doc.**

> **Discussion Q8:** Prometheus visits your pods once a minute and reads their numbers. Your app never sends it anything. Name one advantage and one cost of collecting metrics this way instead of having each system push its own.

### Step 2: Make something happen

You need the app reachable inside the VM. In another terminal, run:

```
kubectl port-forward service/web 8080:8080
```

You only need it inside the VM this time, so there is no `--address` flag. Now, in a terminal that is not running a port-forward, run the CPU query from Step 1 and note the number for your `web` pod. Then send two minutes of requests at the app:

```
timeout 120 sh -c 'while true; do curl -s -o /dev/null http://localhost:8080/; done'
```

When it finishes, run the CPU query again. The `web` pod's number should be higher than your baseline. The `db` pod's number may move a little too, since each page load asks the database for the tickets.

### Step 3: Change the cluster through OpenTofu and watch it appear

This ties last week to this one. Go to `week-5/` and add a second replica of the web app, the same way you did in Week 5:

```
cd ~/inet4031-<your-username>/week-5
sed -i 's/replicas = 1/replicas = 2/' web.tf
tofu apply
cd ..
```

Type `yes` at the prompt. Then ask about the replicas straight away, and again every minute or so:

```
./week-6/pq.sh 'sum by (deployment) (kube_deployment_status_replicas{namespace="default"})'
```

It should change from `1` to `2` for `web`. It does not change instantly, which Q9 asks about.

**Take a screenshot of the output showing `deployment=web -> 2`, and add it to your Google Doc.**

Now put it back. Do not commit this change:

```
cd week-5
sed -i 's/replicas = 2/replicas = 1/' web.tf
tofu apply
cd ..
git status
```

Type `yes`. `git status` should show nothing modified under `week-5/`, which confirms the file is back to what it was.

> **Discussion Q9:** After you ran `tofu apply`, how long did Prometheus take to show the second replica, and why was it not instant?

### Security checkpoint

**Covered:**

- The workflow's token is read-only, its actions are pinned to exact commits, and the checkout does not leave credentials on the runner
- CI needs no secrets at all, because `terraform.tfvars` and the state file never leave your VM
- Prometheus has no login, so it is reachable only through a port-forward on the VM's own loopback address
- The Prometheus server has a memory limit, which closes one of the gaps from Weeks 4 and 5 for this component
- No new passwords were created this week, so there are no new secrets to protect

**Not covered, worth knowing about:** your `gh` token can now change workflow files in any repository you can write to, and you can remove that scope again with `gh auth refresh -h github.com -r workflow` when you no longer need it. `node-exporter` runs on the VM's own network, with access to its process list and a view of its root filesystem, so that it can report on the VM, which is more access than most pods get. The chart also creates cluster-wide read permissions for Prometheus, and nothing restricts which pods can talk to each other. Prometheus keeps its data on temporary storage, so restarting it erases the history.

---

## Part 9: Document What You Built

Create `week-6/README.md`. From your repo root:

```
cd ~/inet4031-<your-username>
touch week-6/README.md
```

Open it in VS Code, paste in the following, and save:

````markdown
# Week 6, GitHub Actions and Observability

## What this does
- A GitHub Actions workflow (`.github/workflows/opentofu-checks.yml`) that runs `tofu fmt -check`, `tofu init`, and `tofu validate` on every pull request that changes `week-5/`.
- Prometheus on the local k3s cluster, installed with Helm from the `prometheus` chart, plus `pq.sh`, a small script that asks it questions.

## Requirements
- Helm
- The Week 5 stack running on k3s
- `gh` signed in with the `workflow` scope, to push workflow files

## Install Prometheus
```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  --create-namespace \
  --values week-6/prometheus-values.yaml
```

## Ask it a question
```
kubectl port-forward --namespace monitoring service/prometheus-server 9090:80
./week-6/pq.sh 'up'
```
Run the port-forward in its own terminal and the script in another.

## Remove it
```
helm uninstall prometheus --namespace monitoring
```

## Known limitation
Prometheus keeps its data on temporary storage, so restarting its pod erases the history. It has no login, which is why the port-forward listens only on the VM's loopback address.
````

---

## Part 10: Branch, Commit, and Open a Pull Request

Same workflow as the last three weeks. Run the blocks one at a time and check each result. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git checkout -b add-monitoring
git add week-6/prometheus-values.yaml week-6/pq.sh week-6/README.md
git status
```

`git add` should print nothing, and `git status` should list exactly three files under `Changes to be committed`. If `week-5/web.tf` shows up as modified, you left the replicas at 2: change it back, run `tofu apply`, and do not commit it.

> **⚠️ If `git add` prints `fatal: pathspec ... did not match any files`,** nothing was staged. One of the three files is missing or in the wrong folder, so check with `ls week-6/`.

```
git commit -m "feat: add prometheus via helm and a query helper"
git push origin add-monitoring
gh pr create --fill
gh pr checks
```

The last command should report `no checks reported`. That is correct. This pull request only changes `week-6/`, and your workflow only runs for changes under `week-5/`, so nothing ran. That is the `paths` filter doing its job.

Review the diff yourself, then:

```
gh pr merge --merge --delete-branch
```

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

```
git checkout master
git pull origin master
git branch -d add-monitoring
```

> **Discussion Q10:** You installed Prometheus with the Helm command line, not with OpenTofu. Compared with last week's stack, what could drift or be lost, and how would you bring the Helm release under OpenTofu's control?

---

## Deliverables

Screenshots showing:

1. `gh auth status` with the `workflow` scope listed
2. The passing check on your first pull request
3. The failed check with the `tofu fmt` diff visible in its log
4. The same pull request with the check passing after the fix
5. `helm list --namespace monitoring` showing the release as `deployed`
6. `kubectl get pods --namespace monitoring` with everything `Running`
7. The output of `./week-6/pq.sh 'up'`
8. The output of the memory query for the `default` namespace, showing `web` and `db`
9. The replicas query showing `deployment=web -> 2` after the OpenTofu change
10. Your merged pull request for the monitoring files

Files that should exist in your repo:

- `.github/workflows/opentofu-checks.yml`
- `week-5/.terraform.lock.hcl` (updated with checksums for both platforms, if Part 2 Step 2 changed it)
- `week-6/prometheus-values.yaml`
- `week-6/pq.sh`
- `week-6/README.md`

Things that should **not** appear anywhere in your repo:

- `week-5/terraform.tfvars`, any `.tfstate` file, or `week-5/.terraform/` (your `.gitignore` from Week 5 still covers these)
- A `week-5/web.tf` with `replicas = 2`

Leave Prometheus running when you finish, you do not need to uninstall it.

Plus answers to all ten discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

You now have a stack that is defined in code, checked automatically on every pull request, and observable. Two gaps are visible from here. The checks stop at `validate`, because the runner cannot reach your VM, and the monitoring stack was installed with a command instead of with code, which is what Discussion Q10 asks about.

Next week is about CI/CD, with more GitHub Actions. The workflow you wrote this week is the CI half: it checks a change, and then a person still has to carry that change into the cluster by hand. The CD half is delivery, getting a change that passed its checks to the place it runs without someone typing the commands. The first gap above is the one that makes that hard, since a runner on the internet cannot reach a cluster inside your VM. Keep this week's stack and your workflow in place, because next week builds on both.

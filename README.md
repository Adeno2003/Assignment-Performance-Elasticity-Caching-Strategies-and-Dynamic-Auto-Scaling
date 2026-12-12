# Week 07 · Performance & Elasticity: Caching Strategies and Dynamic Auto-Scaling

**Shelf Lookup** is a small inventory app. When someone asks for the same item twice, a shared Redis cache saves the second lookup. When many people ask for different items at once, Kubernetes starts more copies of the app.

**Measured in [GitHub Actions run 48938727006](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling/actions/runs/48938727006)** · 531.33 ms on a miss, 1.72 ms on a hit from a different pod, and 2 → 6 → 2 ready pods under load.

[Architecture](#architecture) · [QA results](#qa-results) · [Configuration review](#configuration-review) · [AI disclosure and prompts](#ai-disclosure-and-prompt-appendix) · [Setup](#setup) · [Live test](#live-test) · [Automated tests](#automated-tests)

## Architecture

```mermaid
flowchart TD
    Load["Load job · 10 clients"] --> Service["Catalog Service · load balancer"]
    Service --> Pool["Flask app · 2 to 6 pods"]
    Browser["Browser · local port 8081"] -->|Port-forward to one pod| Pool
    Pool -->|GET item key| Redis[("Shared Redis cache")]
    Redis -->|HIT · return saved item| Pool
    Pool -->|MISS| Read["Simulated inventory read · 500 ms + CPU work"]
    Read -->|SET with 60 s expiry| Redis
    Metrics["Metrics Server"] -->|CPU samples| HPA["Horizontal Pod Autoscaler"]
    HPA -->|Adjust replica count| Pool
```

1. **Check Redis.** The [Flask route](app/server.py#L61-L76) handles `GET /api/data/42` and looks up `catalog:v1:42`. Every pod uses the same Redis Service.
2. **On a miss**, the pod waits 500 ms to simulate a database read, computes an inventory revision and saves the value with a 60-second expiration. It returns `X-Cache: MISS`.
3. **On a hit**, the pod returns the saved JSON with `X-Cache: HIT`. This cache-aside pattern skips the slow work. `X-Pod` identifies the responding instance. `Cache-Control: no-store` keeps the browser from serving its own copy.
4. **Under load**, the [Kubernetes Service](k8s/catalog.yaml#L39-L46) spreads new connections across ready pods. The [autoscaler](k8s/hpa.yaml) uses average CPU utilization to change the size of the Deployment. A burst of new IDs forces cache misses and raises CPU usage.

## QA results

The [test job](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling/actions/runs/48938727006/job/150518255640) passed on [fedef41](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling/commit/fedef41aa67cfcc447c2045e4eb27a38b4a98a5e). The following measurements come from that run. [See the recorded responses, CPU samples and replica counts](qa/results.md).

| Check | Observed result | Status |
| --- | --- | --- |
| Cache hit on a different pod | Item 4827 took **531.33 ms** on a MISS and **1.72 ms** on a HIT. Both returned 200 and identical data. The hit met the under-15-ms target. | Pass |
| Redis expiration | TTL fell from **60 to 58 seconds**. After expiry Redis returned `-2` and the next read returned `200 MISS`. | Pass |
| Browser and headers | Chromium showed **523.8 ms** for MISS and **14.5 ms** for HIT. Both requests returned 200 with the expected `X-Cache` values. No browser errors were recorded. | Pass |
| Load and CPU | Ten clients made **2,203 uncached requests** with **0 errors**. CPU peaked at **247%** of requested CPU, above the 50% target. | Pass |
| Automatic scale-up | The app started with **2** ready pods. The first sample with **6** ready pods came 56.4 seconds after the baseline. | Pass |
| Cooldown and recovery | The HPA kept 6 pods as CPU fell below target, then reduced the count to **5** and finally **2** at 281.5 seconds. | Pass |
| Health and logs | Surviving app pods had **0 restarts**. The final app log check found no Redis availability warnings or Python tracebacks. | Pass |

The browser includes page-side timing. The cluster test measures HTTP from inside a pod. Each pair comes from a single trial. Timings vary by machine and network.

## Configuration review

**Correction to the first draft.** The original policy set the CPU target and replica range but left scale-down timing to the cluster defaults. A brief lull can end before traffic has really fallen. The [final HPA policy](k8s/hpa.yaml#L19-L27) sets a **60-second scale-down stabilization window** and limits each direction to four pods per 15 seconds. Scale-up has no stabilization delay. Kubernetes considers recent recommendations, so the return to two pods can take longer than 60 seconds after the job stops.

| Review question | Decision and evidence |
| --- | --- |
| Can a different pod reuse the data? | Yes. [Every pod connects to the Redis Service](k8s/catalog.yaml#L18-L19). The test used two different pod IPs for the same item and checked both response bodies. |
| Can a popular key live forever? | The app [sets the expiry in the same write](app/server.py#L65-L73) and uses a plain GET on hits. Reading a key leaves its deadline unchanged. |
| Can the HPA calculate utilization? | Each web container [requests 50m CPU and 64 MiB memory](k8s/catalog.yaml#L21-L23) and has limits of 300m and 128 MiB. The 50% target is about 25m per pod. A value over 100% means usage exceeded the request. |
| What if Redis goes down? | [Readiness checks Redis and liveness checks the web process](app/server.py#L44-L58). One Redis instance remains a single point of failure. Its data is temporary, and simultaneous misses can repeat the same work. |

## AI disclosure and prompt appendix

ChatGPT (Codex) built the Shelf Lookup application, its Docker and Kubernetes configuration, and the automated tests in an earlier version of this project. For this assignment repository, Codex reused that implementation, updated the setup guide and ran the browser and cluster tests through GitHub Actions. It also checked the results against the assignment and prepared the QA record.

The draft used shared Redis, an explicit expiration and CPU requests. Its missing setting was an explicit scale-down window. Codex revised the HPA during the draft review. The [configuration review](#configuration-review) explains the change and the tests that check it.

<details>
<summary>Exact prompts for this assignment repository</summary>

The Week 07 assignment brief supplied the technical requirements. The example architecture prompt in that brief was an instructor example. These are the requests for this repository, in order.

**Implementation**

> [https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling) do this assignment

**Check the title against the brief**

> [https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling)  do this matches my assignment title?

**Review and improve the repository against the rubric**

> [https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling) make this repo 100/100

</details>

## Setup

Use Git, Docker Desktop with Linux containers, Minikube and kubectl. Allocate at least two CPUs and 3.2 GB of memory to the Minikube cluster, plus headroom for Docker and the host. Python 3.10+ is needed only for the test runners. Run all commands from the project directory after cloning.

```sh
git clone https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling.git
cd Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling
```

### Start Minikube, Redis and the app

This is the full demo. It uses a dedicated local profile called `elasticity` and namespace `shelf-lab`. Start Docker first.

```sh
minikube start -p elasticity --driver=docker --cpus=2 --memory=3200 --kubernetes-version=v1.34.0
minikube -p elasticity addons enable metrics-server
kubectl --context elasticity -n kube-system rollout status deployment/metrics-server --timeout=180s
kubectl --context elasticity wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=180s
docker build -t shelf-lookup:v1 .
docker pull redis:7.2.17-alpine
minikube -p elasticity image load shelf-lookup:v1
minikube -p elasticity image load redis:7.2.17-alpine
kubectl --context elasticity create namespace shelf-lab --dry-run=client -o yaml | kubectl --context elasticity apply -f -
kubectl --context elasticity -n shelf-lab apply -f k8s/
kubectl --context elasticity -n shelf-lab rollout status deployment/redis --timeout=120s
kubectl --context elasticity -n shelf-lab rollout status deployment/catalog --timeout=120s
kubectl --context elasticity -n shelf-lab get hpa,pods
```

Applying `k8s/` creates the [web app](k8s/catalog.yaml), [Redis](k8s/redis.yaml), both Services and the [HPA](k8s/hpa.yaml). Wait for **two ready catalog pods** and a numeric CPU reading. If the target still shows `<unknown>` after a few minutes, check `kubectl --context elasticity -n shelf-lab describe hpa catalog` and the Metrics Server rollout above.

## Live test

### 1. Show the first and second lookup

In **terminal A**, keep this connection open. It selects one pod. The load test below goes through the in-cluster Service.

```sh
kubectl --context elasticity -n shelf-lab port-forward service/catalog 8081:8080
```

Open [Shelf Lookup](http://127.0.0.1:8081). Press **F12 → Network → Fetch/XHR**. Enter **42** and click **Look up item** twice within a minute. Compare both 200 responses, the times and the `X-Cache` headers. Check the Console for errors. If the item was recently used, wait for its TTL to expire before repeating.

In **terminal B**, inspect the same key immediately. Repeat the TTL command a few seconds later. A positive number should decrease. A result of `-2` means the key is gone.

```sh
kubectl --context elasticity -n shelf-lab exec deployment/redis -- redis-cli GET catalog:v1:42
kubectl --context elasticity -n shelf-lab exec deployment/redis -- redis-cli TTL catalog:v1:42
```

To show headers and total HTTP time in a terminal, run the next command twice on a fresh ID. Use `curl.exe` in Windows PowerShell.

```sh
curl -i -w "\nTotal: %{time_total} seconds\n" http://127.0.0.1:8081/api/data/43
```

### 2. Start a load test and watch scaling

In **terminal B**, check the starting state and leave the watch running. On repeat runs, remove the **completed** load job first using the command in [Automated tests](#automated-tests).

```sh
kubectl --context elasticity -n shelf-lab get pods -l app=catalog
kubectl --context elasticity -n shelf-lab get hpa catalog -w
```

In **terminal C**, start the [load job](qa/load-job.yaml). The [Python client](app/load.py) sends new item IDs to the local catalog Service with ten workers. It stops after 120 seconds or 3,000 requests, whichever comes first.

```sh
kubectl --context elasticity -n shelf-lab apply -f qa/load-job.yaml
```

Watch **TARGETS** and **REPLICAS** in B. As CPU rises above 50%, check actual pod readiness in C. Repeat the first two commands as the count changes.

```sh
kubectl --context elasticity -n shelf-lab top pods
kubectl --context elasticity -n shelf-lab get pods -l app=catalog
kubectl --context elasticity -n shelf-lab logs -f job/shelf-load
```

### 3. Verify recovery and health

The job prints its final counts when it finishes. Keep watching B as CPU drops. The HPA should hold the extra capacity and then return to two replicas without a manual scaling command. In C, check that both remaining app pods are ready, review restart counts and inspect recent logs.

```sh
kubectl --context elasticity -n shelf-lab get deploy,hpa,pods
kubectl --context elasticity -n shelf-lab describe hpa catalog
kubectl --context elasticity -n shelf-lab logs -l app=catalog --prefix --tail=20
kubectl --context elasticity -n shelf-lab logs deployment/redis --tail=15
```

Open [health](http://127.0.0.1:8081/healthz) and [readiness](http://127.0.0.1:8081/readyz). If the forwarded pod was removed during scale-down, restart terminal A's port-forward first.

## Automated tests

### Minikube integration test

Start at two ready catalog pods. If a previous `shelf-load` job exists, wait for it to complete before deleting it. Run one load test at a time.

```sh
kubectl --context elasticity -n shelf-lab delete job shelf-load --ignore-not-found
python qa/cluster.py
```

Use `py` on Windows if needed. [The runner](qa/cluster.py) measures a miss and a hit across two pods, checks TTL and expiry, creates a new load job, follows the HPA, and inspects the surviving app pods. Look in `qa-output/results.json` and `qa-output/hpa-timeline.json`.

### Docker Compose and browser test

Compose runs one web container and Redis on a separate network. Use it for quick browser checks. The Kubernetes steps above exercise autoscaling.

```sh
docker compose up --build -d --wait
docker compose ps
```

Open [the Compose app](http://127.0.0.1:8080) and look up item 42 twice. To check the TTL and run [the Chromium test](qa/browser.py), use the commands below. The DEL command clears only the test key for item 92743.

```sh
docker compose exec -T redis redis-cli TTL catalog:v1:42
python -m pip install playwright==1.58.0
python -m playwright install chromium
docker compose exec -T redis redis-cli DEL catalog:v1:92743
python qa/browser.py
docker compose down
```

The browser test saves `qa-output/browser.png` and `qa-output/browser.json`. [GitHub Actions](.github/workflows/verify.yml) runs both suites on code changes and uploads the `shelf-qa` artifact. To pause the local cluster, stop the watch and port-forward with Ctrl+C, then run `minikube stop -p elasticity`.

# Shelf Lookup test record

[Back to the project](../README.md) · [GitHub Actions job 150518255640](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling/actions/runs/48938727006/job/150518255640) · [Tested code at fedef41](https://github.com/Adeno2003/Assignment-Performance-Elasticity-Caching-Strategies-and-Dynamic-Auto-Scaling/tree/fedef41aa67cfcc447c2045e4eb27a38b4a98a5e)

The browser and Minikube checks passed on the Ubuntu 24.04 runner. The tables and JSON below preserve measurements from the job log. All times in the scaling tables start from the idle baseline, just before the load job was submitted.

## What changed during the load test

| Elapsed seconds | CPU vs. request | Desired pods | Ready pods |
| ---: | ---: | ---: | ---: |
| 0.0 | 2% | 2 | 2 |
| 56.4 | 247% | 6 | 6 |
| 112.6 | 167% | 6 | 6 |
| 128.0 | 167% | 6 | 6 |
| 174.1 | 41% | 6 | 6 |
| 220.1 | 41% | 5 | 5 |
| 235.4 | 2% | 5 | 5 |
| 281.5 | 2% | 2 | 2 |

Ten clients made **2,203 successful requests** for fresh IDs. Each request was a cache miss by design. The test first saw six ready pods at 56.4 seconds. The job was reported complete at 128.0 seconds. CPU readings stayed high for a while because the HPA uses sampled metrics.

The last high-CPU sample with six ready pods was at **168.9 s**. The first drop in desired count appeared at **220.1 s**. The measured gap of **51.2 s** is an estimate between samples. The [configured stabilization window](../k8s/hpa.yaml#L24-L27) is **60 s** and applies to recent recommendations. The [test](cluster.py) allows 15 seconds of sampling tolerance. The cluster returned to two ready pods at **281.5 s**.

<details>
<summary>All samples from the baseline and HPA log</summary>

| Elapsed seconds | CPU vs. request | Desired pods | Ready pods |
| ---: | ---: | ---: | ---: |
| 0.0 | 2% | 2 | 2 |
| 0.1 | 2% | 2 | 2 |
| 5.2 | 2% | 2 | 2 |
| 10.3 | 2% | 2 | 2 |
| 15.4 | 2% | 2 | 2 |
| 20.5 | 2% | 2 | 2 |
| 25.7 | 2% | 2 | 2 |
| 30.8 | 2% | 2 | 2 |
| 35.9 | 2% | 2 | 2 |
| 41.0 | 2% | 2 | 2 |
| 46.1 | 2% | 2 | 2 |
| 51.2 | 2% | 2 | 2 |
| 56.4 | 247% | 6 | 6 |
| 61.5 | 247% | 6 | 6 |
| 66.6 | 247% | 6 | 6 |
| 71.7 | 247% | 6 | 6 |
| 76.8 | 247% | 6 | 6 |
| 81.9 | 247% | 6 | 6 |
| 87.0 | 247% | 6 | 6 |
| 92.2 | 247% | 6 | 6 |
| 97.3 | 247% | 6 | 6 |
| 102.4 | 247% | 6 | 6 |
| 107.5 | 247% | 6 | 6 |
| 112.6 | 167% | 6 | 6 |
| 117.8 | 167% | 6 | 6 |
| 122.9 | 167% | 6 | 6 |
| 128.0 | 167% | 6 | 6 |
| 133.1 | 167% | 6 | 6 |
| 138.2 | 167% | 6 | 6 |
| 143.4 | 167% | 6 | 6 |
| 148.5 | 167% | 6 | 6 |
| 153.6 | 167% | 6 | 6 |
| 158.7 | 167% | 6 | 6 |
| 163.8 | 167% | 6 | 6 |
| 168.9 | 167% | 6 | 6 |
| 174.1 | 41% | 6 | 6 |
| 179.2 | 41% | 6 | 6 |
| 184.3 | 41% | 6 | 6 |
| 189.4 | 41% | 6 | 6 |
| 194.5 | 41% | 6 | 6 |
| 199.6 | 41% | 6 | 6 |
| 204.7 | 41% | 6 | 6 |
| 209.9 | 41% | 6 | 6 |
| 215.0 | 41% | 6 | 6 |
| 220.1 | 41% | 5 | 5 |
| 225.2 | 41% | 5 | 5 |
| 230.3 | 41% | 5 | 5 |
| 235.4 | 2% | 5 | 5 |
| 240.5 | 2% | 5 | 5 |
| 245.7 | 2% | 5 | 5 |
| 250.8 | 2% | 5 | 5 |
| 255.9 | 2% | 5 | 5 |
| 261.0 | 2% | 5 | 5 |
| 266.1 | 2% | 5 | 5 |
| 271.2 | 2% | 5 | 5 |
| 276.3 | 2% | 5 | 5 |
| 281.5 | 2% | 2 | 2 |

</details>

## Cache and health measurements

The [browser check](browser.py) opened the Compose app, looked up item 92743 twice and verified both the response headers and the page output.

```json
{
  "requests": [
    {
      "status": 200,
      "cache": "MISS",
      "display": "MISS · 523.8 ms"
    },
    {
      "status": 200,
      "cache": "HIT",
      "display": "HIT · 14.5 ms"
    }
  ],
  "browser_errors": []
}
```

The [cluster check](cluster.py) read item 4827 from two different pod IPs. It timed HTTP inside the cluster, excluding kubectl startup, then checked Redis twice.

```json
{
  "miss": {
    "ms": 531.33,
    "code": 200,
    "cache": "MISS",
    "pod": "catalog-7bddb9649b-4kzpm",
    "data": {
      "id": 4827,
      "item": "Pencils",
      "on_hand": 15,
      "revision": "07ddaf343e87",
      "shelf": "D-28"
    }
  },
  "hit": {
    "ms": 1.72,
    "code": 200,
    "cache": "HIT",
    "pod": "catalog-7bddb9649b-xf5tq",
    "data": {
      "id": 4827,
      "item": "Pencils",
      "on_hand": 15,
      "revision": "07ddaf343e87",
      "shelf": "D-28"
    }
  },
  "ttl_seconds": [
    60,
    58
  ]
}
```

Once load testing finished, Redis reported that the original key no longer existed. A new read had to fetch the item again. Restart counts cover the pods still present at the final check.

```json
{
  "ttl_after_expiry": -2,
  "next_read": "200 MISS",
  "surviving_web_pod_restarts": 0
}
```

## Load job totals and HPA summary

The load generator used the in-cluster catalog Service with a two-minute limit and a cap of 3,000 requests. The HPA target was 50% of requested CPU.

```json
{
  "min": 2,
  "max_ready": 6,
  "back_to": 2,
  "peak_cpu_pct": 247,
  "job_complete_at_s": 128,
  "observed_hold_s": 51.2,
  "baseline_again_at_s": 281.5,
  "configured_window_s": 60,
  "load": {
    "MISS": 2203,
    "HIT": 0,
    "errors": 0
  }
}
```

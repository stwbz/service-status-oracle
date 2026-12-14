# ServiceStatusOracle

An on-chain health oracle for web services and APIs, built as a GenLayer
Intelligent Contract. Agents and dashboards constantly need to answer "is
this service actually up, and is it serving what it claims?" — a question a
normal smart contract cannot answer, because it cannot fetch a URL or judge
whether a page is a real product surface, a maintenance notice, or an error
shell.

ServiceStatusOracle uses GenLayer's native live web access plus LLM judgment
under validator consensus to maintain a public, tamper-evident health record
for any registered service. Uptime is computed from the on-chain probe
record, not self-reported by the service owner.

## Contract

- **Address (GenLayer Studio, chain 61999):** `0x193678c1e3b1107587971a19B2476982aF103AD1`
- **Deploy tx:** `0x188cae3d59157a50650448724d16f6e9479e38eb93c4237e86649abf3fb217c2`
- **Explorer:** https://explorer-studio.genlayer.com/address/0x193678c1e3b1107587971a19B2476982aF103AD1
- **Source:** [`service_status_oracle.py`](service_status_oracle.py)

## Lifecycle

1. **Register** — anyone calls `register_service(name, url, expectation)`,
   where `expectation` is a plain-language description of what a healthy
   response contains (e.g. "JSON with status ok", "landing page naming the
   product").
2. **Probe** — anyone calls `probe(service_id)`. Validators fetch the URL
   live; their LLMs classify it `OPERATIONAL` / `DEGRADED` / `DOWN` with a
   reason code (`SERVING_AS_EXPECTED`, `PARTIAL_OR_DEGRADED_CONTENT`,
   `MAINTENANCE_NOTICE`, `ERROR_PAGE`, `CONTENT_MISMATCH`, `UNREACHABLE`).
   Consensus is over the canonical `STATUS|REASON` string only, never over
   free-text prose. Fetched pages are treated as untrusted evidence;
   embedded instructions are explicitly ignored.
3. **Incident** — a non-operational probe opens an incident; the next
   operational probe resolves it. Probe counters, consecutive failures, and
   incident counts accumulate on-chain.
4. **Retire** — the registrant can `retire_service(service_id)`; probes stop.

## Views

- `get_service(service_id)` — full JSON record (status, counters, incidents).
- `get_uptime_bps(service_id)` — operational probes / total probes, in basis
  points (10000 = 100%).
- `get_service_count()` — number of registered services.

Agents can gate payments, routing, or alerts on a single `get_uptime_bps` or
`get_service` read.

## Live test results (14 Dec 2026, Studio chain 61999)

All writes `FINISHED_WITH_RETURN`; reads verified via `get_service` /
`get_uptime_bps` / `get_service_count`.

| Step | Tx | Result |
|---|---|---|
| Register "Example Domain" (https://example.com) | `0x7578661318527ae7c98495fe6dd9d2800192ed0ea0f44dd9049d6cd3f8cba00d` | service 1 |
| Register "Example Missing Page" (404 URL, dashboard expectation) | `0x4a5edcf01c606feb206f72d1a09d6c289207ed00184747d2d840fc192c40f6f3` | service 2 |
| Probe service 1 | `0x1180765478eda4d88a4ce53592e74bfc9bbe6b742afdfe27c70ca5496b87a1c4` | **OPERATIONAL / SERVING_AS_EXPECTED**, uptime 10000 bps |
| Probe service 2 | `0x5f967204ee1ef743e82e379f362da065794c83f3d2ddd92f53b1b59671cd996c` | **DOWN / UNREACHABLE**, incident opened, uptime 0 bps |

The two probes prove both directions of the incident lifecycle: a healthy
service classified operational against its stated expectation, and a broken
endpoint classified down with an incident opened on-chain.

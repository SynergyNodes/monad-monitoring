# CHANGES: adapting to MF-18 (OTel collector decommission)

Source: Monad Foundation announcement MF-18, 2026-12-08 ("OTEL COLLECTOR DECOMMISSION - MAINNET & TESTNET"),
<https://github.com/monad-xyz/mf-nodeops-comms/blob/main/announcements/mf-18/announcement.txt>
Background doc: <https://docs.monad.xyz/node-ops/upgrade-instructions/prometheus-metrics-migration>

## What MF-18 says

- `otelcol` is deprecated and no longer needed. Monad processes expose Prometheus metrics directly:
  `9143/tcp` monad-bft, `9144/tcp` monad-rpc, `9145/tcp` monad-archiver (`/metrics`).
- Old otelcol endpoints `8888` / `8889` go away. Point Prometheus at the new ports.
- Required on all nodes: `apt remove -y otelcol`; delete firewall rules for 8888/8889 (UFW, iptables, cloud/hardware firewalls);
  make sure 9143/9144/9145 are NOT reachable from the public internet (only your monitoring).
- Validators additionally: allow `84.32.32.227` (Monad Foundation monitoring) to reach `9143`.
- No explicit deadline is given in the announcement (it is "Code Orange", created 2026-12-08T13:39Z).

## What changed in this repo

The repo already had a native-Prometheus mode (Mode 3, scraping `:9143`). The fix is to make that the supported path,
add the new ports, fix the firewall/removal instructions, and mark the OTel modes deprecated. Dashboards are unchanged.

| File | Change |
|---|---|
| `prometheus/prometheus-monad-prom.yaml` | Kept job `monad-node` -> `host.docker.internal:9143` (name must stay: dashboards filter on `job=~"${net}.*"`). Added job `monad-rpc` -> `:9144`. Added commented-out job `monad-archiver` -> `:9145`. Comments explain each. |
| `docker-compose-binary-monad-prom.yaml` | Header comment only (this is now the supported mode). No functional change. |
| `README.md` | Banner + background rewritten for MF-18; modes 1/2 marked deprecated; Mode 3 rewritten: port table, `otelcol` removal, removal of 8888/8889 firewall rules, firewall for 9143/9144/9145 incl. MF IP `84.32.32.227` for validators, warning not to put monad-bft on 9144/9145, troubleshooting step reference fixed. |
| `docker-compose-binary-open-telem*.yaml`, `docker-compose-binary.yaml`, `docker-compose-docker.yaml`, `collector/*.yaml`, `prometheus/prometheus-open-telem.yaml`, `prometheus/prometheus.yaml` | Deprecation header comment only. Kept so nothing breaks for people mid-migration; safe to delete later. |
| Dashboards, datasource, textfile-collector, `.env` | Not changed. |

## Node-side actions (on each Monad node, as root)

1. Check `/home/monad/monad-bft/config/node.toml`: `[metrics]` must not say `enabled = false`, and `listen_addr` should be `0.0.0.0:9143`
   (Prometheus runs in Docker, so `127.0.0.1` will not work). Do NOT leave it on `9144`/`9145` (now monad-rpc / monad-archiver). Restart `monad-bft` only if you change it.
2. Remove the collector:
   ```bash
   systemctl stop otelcol
   apt remove -y otelcol
   ```
   Also remove any `--otel-endpoint` from your own startup config.
3. Remove firewall rules for 8888/8889:
   ```bash
   ufw status numbered
   ufw delete allow 8888
   ufw delete allow 8889
   iptables -S | grep -E '8888|8889'    # only if you added iptables rules by hand
   ```
   and the same in any cloud / hardware firewall.
4. Add metrics firewall rules (allow rules must sit above the deny rules):
   ```bash
   ufw insert 1 allow proto tcp from 172.31.250.0/24 to any port 9143 comment 'monad-monitoring prometheus'
   ufw insert 1 allow proto tcp from 172.31.250.0/24 to any port 9144 comment 'monad-monitoring prometheus'
   # monad-archiver only: ufw insert 1 allow proto tcp from 172.31.250.0/24 to any port 9145 comment 'monad-monitoring prometheus'
   # VALIDATORS ONLY:
   ufw insert 1 allow proto tcp from 84.32.32.227 to any port 9143 comment 'Monad Foundation monitoring'
   ufw deny 9143/tcp comment 'Block public access to metrics port'
   ufw deny 9144/tcp comment 'Block public access to metrics port'
   ufw deny 9145/tcp comment 'Block public access to metrics port'
   ufw status numbered | grep -E '9143|9144|9145'
   ```
   If you already have UFW rules for these ports, delete them first so the order is right.
5. Docker-published ports (3000 Grafana, 9090 Prometheus, 9100 node-exporter) bypass UFW. Bind to loopback or restrict at the cloud firewall if not needed publicly.

## Deploy the monitoring stack (monitoring host, usually the node itself)

```bash
cd /home/monad/monad-monitoring
git pull            # or apply: git apply monad-otel-fix.patch
# if you were on Mode 1 or 2:
docker compose -f docker-compose-binary-open-telem.yaml down --remove-orphans     # (or ...-local.yaml)
docker compose -f docker-compose-binary-monad-prom.yaml up -d
```
If the node does not run monad-rpc, delete the `monad-rpc` job from `prometheus/prometheus-monad-prom.yaml`; if it runs monad-archiver, uncomment that job. Then `docker compose -f docker-compose-binary-monad-prom.yaml restart prometheus`.
Prometheus history does not carry over from the OTel modes (same as before).

## Verify

```bash
# endpoints answer locally
for p in 9143 9144 9145; do echo "== $p"; curl -s -m 5 http://127.0.0.1:$p/metrics | head -3; done
# collector gone
dpkg -l otelcol; systemctl status otelcol; ss -ltn | grep -E ':8888|:8889'     # expect: not installed / not found / no output
# not public: from ANOTHER machine, these must fail/time out
curl -m 5 http://<node_public_ip>:9143/metrics
# Prometheus targets (monad-node, monad-rpc, node should be "up")
curl -s -m 5 http://127.0.0.1:9090/api/v1/targets | grep -o '"job":"[^"]*"\|"health":"[^"]*"'
# dashboards need these series; every one should return a value:
for m in monad_execution_ledger_block_num monad_execution_ledger_num_commits monad_execution_ledger_num_tx_commits \
  monad_state_blocksync_events_payload_response_successful monad_state_consensus_events_creating_empty_block_proposal \
  monad_state_consensus_events_failed_ts_validation monad_state_consensus_events_local_timeout \
  monad_state_consensus_events_rx_execution_lagging monad_statesync_last_target monad_statesync_progress_estimate \
  monad_bft_txpool_create_proposal; do
  printf '%-70s ' $m; curl -s 'http://127.0.0.1:9090/api/v1/query' --data-urlencode "query=$m" | grep -o '"result":\[[^]]\{0,1\}' | head -1
done
# validators: confirm Monad Foundation is scraping (from the Monad doc)
tcpdump -nn -i any src port 9143 and dst host 84.32.32.227
```
In Grafana the `net` dropdown should show `monad-node`.

## Unverified / open questions (could not be checked without a node)

1. **Metric names on the native endpoint.** The dashboards use 11 `monad_*` series (list above) that were named by the OTel pipeline.
   Monad docs say the native endpoint is Prometheus-format, and this repo's Mode 3 already claimed the same dashboards work, but I could not
   confirm each series exists with identical names/labels on `:9143`. Run the verify loop; any empty result means that panel needs a query rename.
   Execution-side series (`monad_execution_*`, `monad_statesync_*`) are the likeliest to differ, since MF-18 lists only bft/rpc/archiver.
2. **Contents of `:9144` and `:9145`** are not documented anywhere I could find, so no dashboard uses them. They are only scraped so the data is stored.
3. **Port clash:** Monad's migration doc uses `9144` as the example custom monad-bft port; MF-18 now assigns 9144 to monad-rpc. If any validator was moved to 9144, move it back to 9143 (or pick a non-conflicting port and update `metrics_port` in validator-info).
4. The migration doc says "Do not run this procedure. Wait for the official Monad Foundation announcement." MF-18 is that announcement.
5. **Validators:** no explicit deadline in MF-18, but remove `otelcol` and open `9143` to `84.32.32.227` soon so MF monitoring keeps seeing you.
6. Nothing was run against any real node or server; checks below are static only.
7. Grafana datasource is still named `Open-Telemetry-Prometheus` (cosmetic; renaming could break the dashboards' default-datasource lookup, so left alone).

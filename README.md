# Grafana Loki for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Grafana Loki](https://github.com/grafana/loki)
— a log aggregation system with a LogQL query API —
for TerraMaster NAS devices running TOS 7.0+.

Single container; log chunks and the TSDB index stay
in the app folder, no external database or object
storage. Send logs via Promtail/Alloy or the push
API and explore them via Grafana or the query API
(there is no built-in dashboard). Anonymous usage
reporting is disabled. There is no authentication
(single-tenant): anyone who can reach it can push
and query logs. Packaged from the official Docker
Hub image, `grafana/loki:3.6.0` (amd64 + arm64).

## License

Grafana Loki is released under the **AGPL-3.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: it serves plain HTTP and has no
authentication, so use it only on a trusted LAN and
never expose it to the internet. The first download
is about 41 MB.

## Package contents

The submitted package (`loki-fe2131art.tar.gz`, one
per architecture) contains `config.ini`,
`docker-compose.yml`, `loki-fe2131art.lang` and
`loki-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.

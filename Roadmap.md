Future releases and plans for new features and improvements. 

Treat this page as an approximate plan for future releases, as it's forming while actively testing by community, so anything could be changed in terms of direction of development.

## v1.0.x

- [x] [[v1.0.4]]
- [x] [[v1.0.5]]
- [x] [[v1.0.6]]

## v1.1.x

- [x] [[v1.1.0]]

## Potential future features

This features are currently in a r&d stage and not landed in any future releases but could possibly be planned

- `audit` command combining `arp` + `ndp` + `ping` + `udp` + `tcp` + `os` + `trace` + `tls` into a single report
  - possible option for report output format (JSON/HTML/XML)
  - possible `diff` mode to compare reports
- `snmp` command for probing routers, switches, modems, NAS, etc.
- `monitor` improvements
  - state saving
  - `--alert` hooks on unusual network activity
  - `monitor traffic` per-host alongside with BPF
- `graph` breakdown by two modes (`active`/`passive`, assuming that the current implementation is already an active topology gather)
  - `passive` for topology gathering via traffic sniffing
- GUI alongside with CLI
  - possible online topology construction and monitoring
- (*v2.x.x*) replacing Scapy with an own packet manipulation backend in Rust or C 
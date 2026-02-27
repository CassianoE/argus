# Argus — Module Reference

Cada modulo e um GenServer independente dentro de sua Phase.

## Phase 1 — Discovery

| Modulo | Arquivo | Responsabilidade |
|--------|---------|-----------------|
| SubdomainEnum | `lib/argus/discovery/subdomain_enum.ex` | Wordlist brute, CT logs, DNS zone transfer, web scrape, recursive |
| DNSRecords | `lib/argus/discovery/dns_records.ex` | Resolve A/AAAA/CNAME/MX/TXT/NS/SOA por host |
| WhoIs | `lib/argus/discovery/whois.ex` | Lookup de registro de dominio |
| CTLogClient | `lib/argus/discovery/ct_log_client.ex` | Cliente HTTP para crt.sh |

## Phase 2 — Enumeration

| Modulo | Arquivo | Responsabilidade |
|--------|---------|-----------------|
| PortScanner | `lib/argus/enumeration/port_scanner.ex` | TCP connect scan (quick/standard/full) |
| ServiceDetection | `lib/argus/enumeration/service_detection.ex` | Banner grabbing, version detection |
| TechFingerprint | `lib/argus/enumeration/tech_fingerprint.ex` | Headers, cookies, HTML, favicon hash |
| SSLAnalyzer | `lib/argus/enumeration/ssl_analyzer.ex` | Cert chain, protocol, ciphers, HSTS |
| HeaderSecurity | `lib/argus/enumeration/header_security.ex` | CSP, CORS, X-Frame, cookies flags |

## Phase 3 — Testing

| Modulo | Arquivo | Responsabilidade |
|--------|---------|-----------------|
| DirectoryFuzzer | `lib/argus/testing/directory_fuzzer.ex` | Common paths + tech-specific paths |
| MisconfigDetector | `lib/argus/testing/misconfig_detector.ex` | Admin panels, defaults, debug, CORS, open redirect |
| VulnChecker | `lib/argus/testing/vuln_checker.ex` | SQLi, XSS, path traversal, SSRF, subdomain takeover |

## Core / Shared

| Modulo | Arquivo | Responsabilidade |
|--------|---------|-----------------|
| ScanManager | `lib/argus/scans/scan_manager.ex` | DynamicSupervisor de scans |
| ScanSupervisor | `lib/argus/scans/scan_supervisor.ex` | Supervisor de um scan (3 phases) |
| ScanRunner | `lib/argus/scans/scan_runner.ex` | GenServer orquestrador de fases |
| ScanConfig | `lib/argus/scans/scan_config.ex` | Parsing/validacao de config |
| ClusterManager | `lib/argus/distribution/cluster.ex` | Discovery e conexao de nos |
| HashRing | `lib/argus/distribution/hash_ring.ex` | Consistent hashing |
| WorkDistributor | `lib/argus/distribution/work_distributor.ex` | Distribui hosts entre nos |
| RateLimiter | `lib/argus/network/rate_limiter.ex` | Governor de concorrencia |
| DNS | `lib/argus/network/dns.ex` | Wrapper DNS |
| HTTP | `lib/argus/network/http.ex` | Wrapper HTTP com retry |
| TCP | `lib/argus/network/tcp.ex` | Wrapper TCP connect |
| SSL | `lib/argus/network/ssl.ex` | Wrapper SSL |
| WordlistLoader | `lib/argus/wordlists/loader.ex` | Carrega wordlists de priv/ |
| SecurityScore | `lib/argus/reporting/score.ex` | Calcula score 0-100 |
| JSONReport | `lib/argus/reporting/json_report.ex` | Gera relatorio JSON |
| HTMLReport | `lib/argus/reporting/html_report.ex` | Gera relatorio HTML |

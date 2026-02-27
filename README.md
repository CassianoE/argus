# Argus

**Distributed Recon & Security Engine** built in Elixir/OTP.

> *Argus Panoptes* — the hundred-eyed giant of Greek mythology who never slept.
> In Argus, each GenServer is an eye: scanning subdomains, ports, headers, certificates, directories, misconfigs — all in massive parallelism, all at once.

Point it at your domain and it does the rest: discovers the full attack surface, enumerates services and technologies, tests for known vulnerabilities and common misconfigurations. Results stream in real-time via a LiveView dashboard.

```
$ argus scan example.com

Phase 1: Discovery     [completed]  (12s)  47 subdomains, 23 DNS records
Phase 2: Enumeration   [47/47 hosts]  127 open ports, 89 services, 3 SSL issues
Phase 3: Testing       [waiting...]

Findings: 2 critical | 7 high | 15 medium | 23 low | 41 info
```

## Why

In the age of vibe coding, where AI-generated code ships to production without security review, having a tool that shows you what's exposed isn't a luxury — it's a necessity.

Recon tools exist but they're fragmented. A full reconnaissance today requires running subfinder, then nmap, then ffuf, then nuclei, then testssl — then manually stitching results together. These are excellent tools individually, but they don't talk to each other.

Argus unifies this into an automated pipeline: the output of one phase feeds the next. Found subdomains? Scan their ports. Found open ports? Identify services. Found HTTP services? Fuzz directories and test headers. All orchestrated, all parallel, all visible in real-time.

## Architecture

Three-phase pipeline where each phase feeds the next:

```
Target
 |
 +-- Phase 1: Discovery
 |     Subdomain enumeration (wordlist, CT logs, DNS zone transfer)
 |     DNS records (A, AAAA, MX, TXT, CNAME, NS, SOA)
 |     WhoIs lookup
 |
 +-- Phase 2: Enumeration
 |     Port scanning (TCP connect, top 100/1000/65535)
 |     Service detection (banner grabbing)
 |     Tech fingerprinting (headers, cookies, HTML, favicon)
 |     SSL/TLS analysis (certs, ciphers, protocols)
 |     Security header analysis (CSP, CORS, HSTS, cookies)
 |
 +-- Phase 3: Testing
       Directory fuzzing (common + tech-specific paths)
       Misconfiguration detection (admin panels, debug mode, CORS)
       Vulnerability checks (SQLi, XSS, open redirect, SSRF)
```

Each phase is an independent OTP Supervisor tree. Each module is a GenServer that can fail without affecting others. A crash in the SSL analyzer doesn't stop the port scanner. A crash in one scan doesn't affect other scans.

### OTP Supervision Tree

```
Argus.Supervisor
 +-- Argus.Repo (Postgres)
 +-- Phoenix.PubSub (real-time updates)
 +-- Argus.ScanManager (DynamicSupervisor)
 |     +-- ScanSupervisor (per scan)
 |           +-- ScanRunner (orchestrates phases)
 |           +-- Phase1.Supervisor -> SubdomainEnum, DNSRecords, WhoIs
 |           +-- Phase2.Supervisor -> PortScanner, ServiceDetection, TechFingerprint, SSL, Headers
 |           +-- Phase3.Supervisor -> DirectoryFuzzer, MisconfigDetector, VulnChecker
 +-- Argus.ClusterManager (multi-node distribution)
 +-- ArgusWeb.Endpoint (API + LiveView dashboard)
```

### Distribution

Multiple Argus nodes form an Erlang cluster. Scans and hosts are distributed via consistent hashing. If a node dies, work is redistributed to surviving nodes. Leader election ensures singleton processes (like cron) run on exactly one node.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Elixir 1.19 / OTP 28 |
| Web | Phoenix 1.8, LiveView |
| Database | PostgreSQL 16 |
| Distribution | Horde (distributed supervisor), libring (consistent hashing) |
| HTTP Client | Req |
| Infrastructure | Terraform, AWS (ECS Fargate, RDS, S3, SQS) |
| CI/CD | GitHub Actions |
| Containers | Docker (multi-stage build) |

## Getting Started

### Prerequisites

- Elixir >= 1.15
- PostgreSQL 16
- Docker & Docker Compose (optional, for Postgres)

### Setup

```bash
# Clone
git clone git@github.com:CassianoE/argus.git
cd argus

# Start Postgres (if using Docker)
docker-compose up -d

# Install deps, create DB, setup assets
mix setup

# Start the server
mix phx.server
```

Visit `http://localhost:4000`.

### Running Tests

```bash
mix test
```

## API

```
POST   /api/scans              Create a new scan
GET    /api/scans/:id          Scan status and stats
GET    /api/scans/:id/findings Findings (filterable by severity, phase, module)
GET    /api/scans/:id/hosts    Discovered hosts with ports and tech
POST   /api/scans/:id/cancel   Cancel a running scan
GET    /api/scans/:id/report   Full report (JSON or HTML)
GET    /health                 Health check
```

## Finding Severities

| Severity | Examples |
|----------|----------|
| **Critical** | Exposed `.env` file, Redis without auth, confirmed SQLi |
| **High** | Dangling CNAME, exposed database port, debug mode on, weak TLS ciphers |
| **Medium** | Missing SPF/DMARC, TLS 1.0/1.1 enabled, missing CSP, directory listing |
| **Low** | Missing X-Content-Type-Options, domain without lock |
| **Info** | Subdomain found, technology identified, open port |

## Project Structure

```
lib/
  argus/
    scans/          # Scan schemas, manager, supervisor, runner
    discovery/      # Phase 1: subdomain enum, DNS, WhoIs
    enumeration/    # Phase 2: port scan, service detection, SSL, headers
    testing/        # Phase 3: fuzzing, misconfig, vuln checks
    findings/       # Finding schema and severity logic
    hosts/          # Host, port, technology schemas
    distribution/   # Cluster management, hash ring, work distribution
    reporting/      # JSON/HTML report generation, security scoring
    network/        # DNS, HTTP, TCP, SSL wrappers + rate limiter
    wordlists/      # Wordlist loader
  argus_web/
    live/           # LiveView pages (scan list, detail, findings, report)
    controllers/    # REST API
    plugs/          # API authentication
docs/
  ARCHITECTURE.md   # Full technical specification
  DATA_MODEL.md     # Database schema reference
  MODULES.md        # Module reference table
```

## Security & Ethics

- Argus is for use on **your own domains and systems** or systems where you have **explicit authorization** to test
- Scanning systems without authorization is illegal in most jurisdictions
- All tests are **non-destructive** (read-only — does not attempt to exploit)
- Respects rate limits and is not designed to be aggressive
- Identifies itself via User-Agent: `Argus Security Scanner`
- Respects `robots.txt` in directory fuzzing (configurable)

## Roadmap

- [x] Project setup, schemas, architecture docs
- [ ] Phase 1 — Discovery (subdomain enum, DNS records, WhoIs)
- [ ] Phase 2 — Enumeration (port scan, service detection, SSL, headers)
- [ ] Phase 3 — Testing (directory fuzz, misconfig, vuln checks)
- [ ] LiveView dashboard with real-time findings
- [ ] CLI interface
- [ ] Multi-node distribution
- [ ] Terraform + AWS deployment
- [ ] CI/CD pipeline

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — full technical specification
- [Data Model](docs/DATA_MODEL.md) — database schema and state machines
- [Modules](docs/MODULES.md) — complete module reference

## License

MIT

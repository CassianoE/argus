# Argus — Distributed Recon & Security Engine

> **Argus Panoptes** — o gigante da mitologia grega com 100 olhos que nunca dormiam.
> Cada GenServer e um olho: escaneando subdominios, portas, headers, certificados, diretorios, misconfigs — tudo em paralelo massivo.

## O que e

Motor de reconhecimento e analise de seguranca distribuido construido em Elixir/OTP. Aponta pro teu dominio e ele faz o resto: descobre a superficie de ataque completa, enumera servicos e tecnologias, testa vulnerabilidades conhecidas e misconfigs comuns. Resultados em tempo real via LiveView. Infra provisionada com Terraform na AWS.

Na era do vibe coding, onde codigo vai pra producao sem review de seguranca, ter uma ferramenta que te mostra o que ta exposto nao e luxo — e necessidade.

## Problema que resolve

Ferramentas de recon existem mas sao fragmentadas. Pra fazer reconhecimento completo hoje voce precisa rodar subfinder, depois nmap, depois ffuf, depois nuclei, depois testssl, colar resultados manualmente e montar um panorama. Sao ferramentas excelentes individualmente, mas nao conversam entre si.

Argus unifica isso num pipeline automatizado: o output de uma fase alimenta a entrada da proxima. Descobriu subdominios? Escaneia as portas de cada um. Achou portas abertas? Identifica os servicos. Identificou servicos HTTP? Faz fuzzing de diretorios e testa headers. Tudo orquestrado, tudo paralelo, tudo visivel em tempo real.

---

## Conceitos centrais

### Scan

Unidade principal. Disparado contra um target (dominio, IP, URL) e percorre as 3 fases automaticamente. Cada scan tem ID, estado, configuracao e timestamps. Persistido no banco com todos os findings.

### Phase

Etapa do pipeline:

- **Phase 1 — Discovery**: subdomain enumeration, DNS records, WhoIs
- **Phase 2 — Enumeration**: port scan, service detection, tech fingerprint, SSL analysis, header security
- **Phase 3 — Testing**: directory fuzzing, misconfig detection, vulnerability checks

Cada phase e um Supervisor tree independente. Quando uma completa, seus resultados alimentam a proxima. Podem ser executadas individualmente.

### Module

Componente especifico dentro de uma phase. Ex: `SubdomainEnum`, `PortScanner`, `SSLAnalyzer`. Cada modulo e um GenServer (ou pool) que sabe fazer uma coisa bem. Modulos sao independentes e podem falhar sem afetar outros.

### Finding

Resultado individual. Cada modulo produz findings tipados: subdominio encontrado, porta aberta, header faltando, diretorio exposto, vulnerabilidade detectada. Findings tem severity (info, low, medium, high, critical), evidencia e recomendacao.

### Target

Alvo do scan. Pode ser dominio (`example.com`), IP (`1.2.3.4`), URL (`https://example.com`) ou range CIDR (`10.0.0.0/24`). O tipo determina quais modulos rodar.

---

## Arquitetura — As 3 fases

```
Target (dominio)
  |
  +-- Phase 1: Discovery
  |     +-- SubdomainEnumeration (wordlist brute, CT logs, DNS zone transfer, web scrape)
  |     +-- DNSRecords (A, AAAA, MX, TXT, CNAME, NS, SOA)
  |     +-- WhoIs
  |     |
  |     +-> Output: subdominios + IPs + DNS map + registrar info
  |
  +-- Phase 2: Enumeration (para cada IP/subdominio encontrado)
  |     +-- PortScanner (TCP connect, top 100/1000/65535)
  |     +-- ServiceDetection (banner grabbing, version detection)
  |     +-- TechFingerprint (headers, cookies, HTML clues, favicon hash)
  |     +-- SSLAnalyzer (cert chain, protocol, ciphers, HSTS)
  |     +-- HeaderSecurity (CSP, X-Frame, CORS, cookies flags)
  |     |
  |     +-> Output: open ports + services + tech stack + SSL issues + missing headers
  |
  +-- Phase 3: Testing (para cada servico HTTP encontrado)
        +-- DirectoryFuzzer (common paths, tech-specific paths)
        +-- MisconfigDetector (admin panels, default creds, debug mode, CORS)
        +-- VulnChecker (SQLi basic, XSS reflected, open redirect, SSRF, subdomain takeover)
        |
        +-> Output: exposed paths + misconfigs + potential vulnerabilities
```

---

## Detalhamento dos modulos

### Phase 1 — Discovery

#### SubdomainEnumeration

Encontra subdominios usando multiplas tecnicas em paralelo:

- **Wordlist bruteforce** — top 10k subdominios comuns, resolve DNS de cada. Com Elixir spawna milhares de tasks simultaneas. Wordlist de 10k entradas que levaria minutos sequencialmente roda em segundos
- **Certificate Transparency logs** — consulta crt.sh (API publica) que indexa certificados SSL emitidos. Se certificado foi emitido pra `staging.example.com`, subdominio existe
- **DNS zone transfer** — tenta AXFR no nameserver (muitos mal configurados entregam a zona inteira)
- **Web scraping** — busca `site:example.com` e extrai subdominios dos resultados
- **Recursive discovery** — subdominios encontrados por um metodo sao checados pelos outros

Concorrencia: configuravel, default 100 DNS queries simultaneas. Pool de GenServers com DynamicSupervisor.

Rate limiting: governor GenServer monitora taxa de erro e ajusta pool via backpressure.

#### DNSRecords

Para cada dominio/subdominio, resolve todos os tipos de registro:

| Tipo | O que revela |
|------|-------------|
| A/AAAA | IPs v4 e v6 |
| CNAME | Aliases (CNAME dangling = subdomain takeover potencial) |
| MX | Servidores de email (Google Workspace, Office 365) |
| TXT | SPF, DKIM, DMARC (misconfig = email spoofing) |
| NS | Nameservers (Cloudflare, Route53) |
| SOA | Autoridade da zona |

Findings: CNAME dangling (high), SPF/DMARC ausente (medium), zone transfer habilitado (high).

#### WhoIs

Registro do dominio: registrar, datas de criacao/expiracao, nameservers, status. Finding: dominio expirando em < 30 dias (medium), sem domain lock (low).

### Phase 2 — Enumeration

#### PortScanner

TCP connect scan. Um GenServer por host, cada um spawna `Task.async_stream` com `max_concurrency` configuravel. Usa `:gen_tcp.connect` com timeout curto (2-3s).

Scan profiles:
- **Quick**: top 100 portas (~10s por host)
- **Standard**: top 1000 portas (~60s por host)
- **Full**: 65535 portas (distribuivel entre nos)

Distribuicao: 3 nos + 30 hosts = 10 hosts por no. Se no cai, redistribui.

#### ServiceDetection

Banner grabbing para cada porta aberta:

| Porta | Probe | Resultado |
|-------|-------|-----------|
| 22 | Espera banner | `SSH-2.0-OpenSSH_8.9p1` |
| 80 | HTTP request | `Server: nginx/1.24.0` |
| 3306 | Greeting packet | MySQL version |
| 6379 | `PING` | Redis sem auth = critical |
| 5432 | Handshake | Postgres exposto = high |

Cada servico tem um "prober" como modulo. Novo servico = novo modulo, zero mudanca no core.

#### TechFingerprint

Identifica tecnologias em servicos HTTP:

- **Headers**: `Server`, `X-Powered-By`, `X-AspNet-Version`
- **Cookies**: `PHPSESSID` = PHP, `_rails_session` = Rails, `csrftoken` = Django
- **HTML**: meta generators, links conhecidos (`wp-content` = WordPress, `_next` = Next.js)
- **JavaScript**: variáveis globais, libraries
- **Favicon hash**: favicon especifico = tecnologia especifica (tecnica do Shodan)

Cada tech identificada alimenta a Phase 3 (quais CVEs testar).

#### SSLAnalyzer

Analisa certificado e configuracao TLS via `:ssl.connect` do Erlang:

- Certificado: emissor, dominio, validade, wildcard, self-signed
- Chain: cadeia de certificacao completa e valida
- Protocolo: TLS 1.0/1.1 habilitado (deprecated = medium)
- Ciphers: cipher fraco (RC4, DES, export = high)
- HSTS: header presente, max-age adequado

#### HeaderSecurity

HTTP response headers contra best practices:

| Header | Check | Severity se ausente |
|--------|-------|-------------------|
| Content-Security-Policy | Presente? Permite inline? | Medium |
| X-Frame-Options / frame-ancestors | Protecao clickjacking | Medium |
| X-Content-Type-Options | nosniff | Low |
| Strict-Transport-Security | max-age >= 31536000 | Medium |
| Referrer-Policy | Presente | Low |
| Permissions-Policy | Presente | Low |
| CORS | `Access-Control-Allow-Origin: *` em API autenticada | High |
| Cookies | HttpOnly, Secure, SameSite | Medium |

### Phase 3 — Testing

#### DirectoryFuzzer

Testa paths comuns, inteligente baseado no tech stack identificado:

- **Sempre**: `.git/HEAD`, `.env`, `.DS_Store`, `backup.zip`, `dump.sql`, `swagger`, `graphql`, `api-docs`
- **WordPress**: `wp-config.php.bak`, `xmlrpc.php`, `wp-json/wp/v2/users`
- **Node/Express**: `node_modules`, `package.json`, `.npmrc`
- **Laravel**: `telescope`, `horizon`, `log-viewer`
- **Django**: `admin`, `__debug__`, `settings.py`
- **Next.js**: `_next/data`, source maps

Concorrencia: default 20 requests/host. Governor monitora 429/503 e reduz automaticamente.

Analise de resposta:
- 200 com body relevante: path exposto (`.env` = critical, `/health` = info)
- 403: path existe mas bloqueado (info)
- 301/302 pra login: admin panel com auth (low)
- Stack trace na resposta: debug mode (high)
- Directory listing: medium

#### MisconfigDetector

- **Admin panels sem auth**: testa `/admin`, `/dashboard`, `/manager` — 200 sem redirect = finding
- **Default credentials**: `admin/admin`, `admin/password` com rate limiting
- **Debug mode**: requests malformados pra provocar stack traces
- **Information disclosure**: versao do server, IPs internos, comentarios HTML sensiveis
- **CORS misconfiguration**: request com `Origin: evil.com` — aceita com credentials = critical
- **Open redirect**: parametros comuns (`redirect`, `url`, `next`) com URL externa
- **Source maps**: tenta `.js.map` — se existe, codigo fonte exposto

#### VulnChecker

Testes nao-destrutivos:

- **SQLi**: `' OR 1=1--` em parametros, detecta por error messages (`SQL syntax`, `mysql_fetch`, `ORA-`, `pg_query`)
- **XSS reflected**: `<script>argus</script>` em parametros, verifica se aparece sem encoding
- **Path traversal**: `../../etc/passwd` em parametros de arquivo
- **SSRF**: parametros que aceitam URL (`url=`, `fetch=`) com callback URL
- **Subdomain takeover**: CNAME dangling + servico alvo pode ser reclamado (Heroku, S3, GitHub Pages)

> Todos os testes sao read-only. Nao tenta exploitar, so detectar. Nao faz brute force pesado, nao injeta persistente, nao modifica dados.

---

## Arvore de supervisao OTP

```
Application
  |
  +-- Argus.Supervisor (one_for_one)
        |
        +-- ArgusWeb.Telemetry
        +-- Argus.Repo
        +-- DNSCluster
        +-- Phoenix.PubSub
        +-- Argus.ScanManager (DynamicSupervisor) --- cria ScanSupervisors sob demanda
        |     |
        |     +-- ScanSupervisor (per scan, one_for_one)
        |           +-- ScanRunner (GenServer, orquestra fases)
        |           +-- Phase1.Supervisor (DynamicSupervisor)
        |           |     +-- SubdomainEnum (GenServer/pool)
        |           |     +-- DNSRecords (GenServer)
        |           |     +-- WhoIs (GenServer)
        |           |
        |           +-- Phase2.Supervisor (DynamicSupervisor)
        |           |     +-- PortScanner (GenServer per host)
        |           |     +-- ServiceDetection (GenServer)
        |           |     +-- TechFingerprint (GenServer)
        |           |     +-- SSLAnalyzer (GenServer)
        |           |     +-- HeaderSecurity (GenServer)
        |           |
        |           +-- Phase3.Supervisor (DynamicSupervisor)
        |                 +-- DirectoryFuzzer (GenServer per host)
        |                 +-- MisconfigDetector (GenServer)
        |                 +-- VulnChecker (GenServer)
        |
        +-- Argus.ClusterManager (GenServer) --- discovery/conexao de nos
        +-- ArgusWeb.Endpoint
```

Fault tolerance granular: se SSLAnalyzer crasha por certificado malformado, so ele reinicia. Port scan continua. Scan continua. Outros scans intactos.

---

## Modelo de dados

### scans

| Coluna | Tipo | Descricao |
|--------|------|-----------|
| id | UUID (PK) | |
| target | string | Dominio, IP ou CIDR |
| target_type | enum | `domain`, `ip`, `cidr`, `url` |
| state | enum | `pending`, `discovery`, `enumeration`, `testing`, `completed`, `failed`, `cancelled` |
| config | jsonb | Phases, concurrency limits, wordlists, scan profile |
| stats | jsonb | Contadores: subdomains_found, ports_scanned, findings_total |
| started_at | timestamp | |
| completed_at | timestamp | |
| duration_ms | integer | |
| node_id | string | No que esta executando |
| inserted_at | timestamp | |
| updated_at | timestamp | |

### hosts

| Coluna | Tipo | Descricao |
|--------|------|-----------|
| id | UUID (PK) | |
| scan_id | UUID (FK) | |
| hostname | string | Ex: `staging.example.com` |
| ip | string | IP resolvido |
| source | string | `wordlist`, `ct_logs`, `dns_zone_transfer` |
| inserted_at | timestamp | |

Indexes: `(scan_id)`, `(scan_id, hostname)`

### ports

| Coluna | Tipo | Descricao |
|--------|------|-----------|
| id | UUID (PK) | |
| host_id | UUID (FK) | |
| port | integer | |
| state | enum | `open`, `closed`, `filtered` |
| protocol | string | Default `tcp` |
| service | string | `http`, `ssh`, `mysql` |
| version | string | `nginx/1.24.0`, `OpenSSH_8.9p1` |
| banner | text | Raw banner response |
| inserted_at | timestamp | |

Indexes: `(host_id)`, `(host_id, port)`

### technologies

| Coluna | Tipo | Descricao |
|--------|------|-----------|
| id | UUID (PK) | |
| host_id | UUID (FK) | |
| port_id | UUID (FK, nullable) | |
| name | string | `WordPress`, `React`, `nginx` |
| version | string | |
| category | string | `cms`, `framework`, `server`, `language`, `cdn` |
| confidence | float | 0.0 - 1.0 |
| evidence | string | `Cookie: PHPSESSID`, `Header: X-Powered-By: Express` |
| inserted_at | timestamp | |

Index: `(host_id)`

### findings

| Coluna | Tipo | Descricao |
|--------|------|-----------|
| id | UUID (PK) | |
| scan_id | UUID (FK) | |
| host_id | UUID (FK, nullable) | |
| port_id | UUID (FK, nullable) | |
| phase | enum | `discovery`, `enumeration`, `testing` |
| module | string | `subdomain_enum`, `ssl_analyzer`, `directory_fuzz` |
| type | string | `missing_header`, `open_redirect`, `exposed_env`, `weak_cipher` |
| severity | enum | `info`, `low`, `medium`, `high`, `critical` |
| title | string | `Missing Content-Security-Policy header` |
| description | text | Explicacao detalhada |
| evidence | jsonb | Request enviado, response recebido, trecho relevante |
| recommendation | text | Como corrigir |
| reference | string | Link pra CWE, OWASP, CVE |
| inserted_at | timestamp | |

Indexes: `(scan_id)`, `(scan_id, severity)`, `(scan_id, phase)`, `(host_id)`

### scan_events (audit log)

| Coluna | Tipo | Descricao |
|--------|------|-----------|
| id | UUID (PK) | |
| scan_id | UUID (FK) | |
| event | string | `scan_started`, `phase_1_complete`, `module_crashed`, `finding_new` |
| metadata | jsonb | Info adicional |
| inserted_at | timestamp | |

Index: `(scan_id, inserted_at)`

---

## Distribuicao e multi-no

### Nivel de scans

Multiplos scans simultaneos: ClusterManager distribui scans inteiros entre nos. Scan A no no 1, Scan B no no 2.

### Nivel de hosts (dentro de um scan)

Scans grandes (500+ subdominios): Phase 2 distribui hosts entre nos via consistent hashing. No 1 escaneia hosts 1-167, no 2 escaneia 168-334, no 3 escaneia 335-500.

### Discovery de nos

AWS: Cloud Map DNS. Local: config estatica ou multicast UDP.

### Failover

No morre → ScanManager detecta via `Node.monitor` → hosts daquele no marcados como "unscanned" → redistribuidos pros nos vivos.

---

## API REST

```
POST   /api/scans              Cria novo scan
GET    /api/scans/:id          Status com stats em tempo real
GET    /api/scans/:id/findings Findings com filtros (severity, phase, module, host)
GET    /api/scans/:id/hosts    Hosts com ports e tech
POST   /api/scans/:id/cancel   Cancela scan
GET    /api/scans/:id/report   Relatorio completo (JSON ou HTML)
GET    /health                 Health check
```

Autenticacao: API key via header `X-API-Key`, configurada via env var, validada via Plug.

### Exemplo — POST /api/scans

```json
{
  "target": "example.com",
  "config": {
    "phases": ["discovery", "enumeration", "testing"],
    "scan_profile": "standard",
    "concurrency": {
      "dns_queries": 100,
      "port_scan": 50,
      "http_requests": 20
    },
    "wordlist": "top10k",
    "ports": "top1000"
  }
}
```

---

## Dashboard LiveView

### Scan List

Lista de scans recentes: target, state (badge animado se running), severity mais alta, contadores, duracao. Botao "New Scan", filtro por state/data.

### Scan Detail (tela principal)

Duas colunas:
- **Esquerda**: pipeline visual com progresso por fase
- **Direita**: feed de findings em tempo real ordenado por severity

Cards no topo: total hosts, ports open, findings por severity.
Mapa de hosts expandivel: clica num host → ports, tech, findings.
Timeline: log cronologico do scan.

### Finding Detail

Titulo, severity badge, modulo, host/port afetado. Descricao, evidencia (request/response), recomendacao, referencia OWASP/CWE.

### Report

Resumo executivo, breakdown por severity, top findings, agrupamento por host. Export HTML e JSON.

---

## CLI

```bash
argus scan example.com                           # Scan completo
argus scan example.com --phase discovery          # So discovery
argus scan example.com --profile quick            # Top 100 ports
argus scan example.com --output json              # Output JSON
argus scan example.com --dns-concurrency 200      # Concorrencia custom
argus findings <scan-id> --severity high,critical # Filtrar findings
argus report <scan-id> --format html -o report.html  # Gerar relatorio
argus cluster status                              # Status do cluster
```

Progress display:

```
Phase 1: Discovery     [completed]  (12s)  47 subdomains, 23 DNS records
Phase 2: Enumeration   [47/47 hosts]  127 open ports, 89 services, 3 SSL issues
Phase 3: Testing       [waiting...]

Findings: 2 critical | 7 high | 15 medium | 23 low | 41 info
```

---

## Telemetry

Eventos emitidos:

```
[:argus, :scan, :start | :complete]
[:argus, :phase, :start | :complete]
[:argus, :module, :start | :complete | :error]
[:argus, :finding, :new]
[:argus, :dns, :query]
[:argus, :http, :request]
[:argus, :port, :probe]
```

Alimentam LiveDashboard e CloudWatch.

---

## Infraestrutura AWS (Terraform)

| Recurso | Spec |
|---------|------|
| VPC | 10.0.0.0/16, 2 AZs, public + private subnets |
| ECS Fargate | 1 vCPU, 2GB RAM, porta 4000, Cloud Map |
| RDS Postgres | db.t3.micro, Postgres 16, subnet privada |
| S3 | Relatorios HTML, wordlists custom |
| SQS | Scan requests assincronos (opcional) |
| ALB | Internet-facing, health check |
| ECR | Container registry |
| IAM | Least privilege |
| CloudWatch | Logs JSON, alarmes |

Organizacao modular: `vpc.tf`, `ecs.tf`, `rds.tf`, `s3.tf`, `sqs.tf`, `alb.tf`, `ecr.tf`, `iam.tf`, `cloudwatch.tf`, `security.tf`, `variables.tf`, `outputs.tf`.

---

## CI/CD (GitHub Actions)

### Test

1. Postgres service container
2. `mix deps.get` → `mix compile --warnings-as-errors` → `mix format --check-formatted` → `mix credo --strict` → `mix test` → `mix dialyzer`

### Deploy

1. Build Docker image (multi-stage)
2. Push ECR
3. Terraform plan → apply
4. ECS force new deployment
5. Health check

---

## Docker

### Dockerfile

Multi-stage: build (deps + compile + assets) → release (runtime only).

### docker-compose.yml (dev)

```yaml
services:
  argus:    # build local, porta 4000, live reload
  postgres: # porta 5432, volume
  localstack: # simula S3 e SQS
```

`docker-compose up` → zero dependencia de conta AWS.

---

## Wordlists

```
priv/wordlists/
  subdomains-top1000.txt
  subdomains-top10k.txt
  directories-common.txt
  directories-by-tech/
    wordpress.txt
    laravel.txt
    nextjs.txt
    django.txt
  default-credentials.txt
```

Curadas do SecLists (repositorio publico de referencia). Usuario pode adicionar wordlists custom via config.

---

## Seguranca e etica

- Para uso em **seus proprios dominios/sistemas** ou com **autorizacao explicita**
- Escanear sem autorizacao e ilegal na maioria das jurisdicoes
- Respeita rate limits, nao e projetado para ser agressivo
- Testes nao-destrutivos (read-only)
- User-Agent: `Argus Security Scanner (github.com/user/argus)`
- `robots.txt` respeitado no directory fuzzing (configuravel)

---

## Estrategia de implementacao

| Versao | Escopo |
|--------|--------|
| **V1** | Setup Phoenix + Ecto, schemas, Phase 1 basica (SubdomainEnum wordlist + DNS), API REST, docker-compose, testes |
| **V2** | Refatorar pra GenServers, DynamicSupervisor, concorrencia real, rate limiter, Phase 2 (PortScanner + ServiceDetection) |
| **V3** | Phase 2 completa (TechFingerprint, SSL, Headers), Dashboard LiveView com real-time, CLI basica |
| **V4** | Phase 3 (DirectoryFuzzer, MisconfigDetector, VulnChecker), Reporting JSON/HTML, security score |
| **V5** | Multi-node, consistent hashing, work distribution, failover, cluster dashboard |
| **V6** | Dockerfile, Terraform, GitHub Actions, S3 integration |
| **V7** | README final, Dialyzer/Credo clean, cobertura > 80%, property-based tests, CHANGELOG |

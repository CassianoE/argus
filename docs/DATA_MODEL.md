# Argus — Data Model

Referencia rapida do modelo de dados. Para detalhes completos, ver `ARCHITECTURE.md`.

## ER Diagram

```
scans
  |-- has_many --> hosts
  |-- has_many --> findings
  |-- has_many --> scan_events

hosts
  |-- has_many --> ports
  |-- has_many --> technologies
  |-- has_many --> findings

ports
  |-- has_many --> technologies
  |-- has_many --> findings
```

## Scan States

```
pending --> discovery --> enumeration --> testing --> completed
                 \            \             \
                  +------------+-------------+--> failed
                                                  cancelled
```

## Finding Severities

| Severity | Cor | Exemplos |
|----------|-----|----------|
| critical | vermelho | `.env` exposto, Redis sem auth, SQLi confirmado |
| high | laranja | CNAME dangling, Postgres exposto, debug mode, weak ciphers |
| medium | amarelo | SPF/DMARC ausente, TLS 1.0/1.1, missing CSP, directory listing |
| low | azul | Missing X-Content-Type-Options, domain sem lock, 403 em admin |
| info | cinza | Subdominio encontrado, tech identificada, porta aberta |

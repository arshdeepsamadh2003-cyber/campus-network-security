# Enterprise Campus Network Security & Application Defense

## Project Overview
This project demonstrates an enterprise campus network protected by an Alpine Linux router and iptables firewall.

## Technologies
- Containerlab
- Docker
- Alpine Linux
- iptables
- OWASP ModSecurity CRS
- OWASP Juice Shop
- PostgreSQL

## Network Addressing

| Network | Subnet | Gateway |
|---|---|---|
| Students | 10.10.10.0/24 | 10.10.10.1 |
| Faculty | 10.10.20.0/24 | 10.10.20.1 |
| IT Admin | 10.10.30.0/24 | 10.10.30.1 |
| Services | 10.10.40.0/24 | 10.10.40.1 |

## Services

| Service | IP | Port |
|---|---|---|
| WAF Proxy | 10.10.40.80 | 8080 |
| Juice Shop | 10.10.40.81 | 3000 |
| PostgreSQL | 10.10.40.100 | 5432 |

## Security Rules
- Default DROP policy on the FORWARD chain.
- Established and related connections are accepted.
- Only IT Admin can initiate SSH connections.
- Faculty and IT Admin can access PostgreSQL.
- Student database access is blocked.
- Web traffic is routed through the ModSecurity WAF.
- Direct backend access is isolated.
- Custom ModSecurity rule blocks SQL injection.

## Build Docker Images

    docker build -t custom-juiceshop:latest images/juiceshop
    docker build -t custom-waf:latest images/modsec

## Deploy

    sudo containerlab deploy -t lab.clab.yml

## Inspect

    sudo containerlab inspect -t lab.clab.yml

## Security Test Results

1. Student web access through WAF: HTTP 200 OK.
2. SQL injection protection: HTTP 403 Forbidden.
3. Faculty database access: Connection succeeded.
4. Student database access: Connection timed out.
5. Admin SSH probe: Connection refused.
6. Student SSH probe: Connection timed out.

## Destroy Lab

    sudo containerlab destroy -t lab.clab.yml

## Project Files
- lab.clab.yml
- config/modsec-custom.conf
- images/juiceshop/Dockerfile
- images/modsec/Dockerfile
- README.md
EOF

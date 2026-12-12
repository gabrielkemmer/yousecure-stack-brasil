# You Secure Stack Brasil — n8n + Evolution API + PostgreSQL + Redis + Backup S3 (Zero Egress)

Stack Docker Compose pronta para produção no Brasil (São Paulo IX.br ~6,6 ms), pensada para agências de automação, operações de WhatsApp e SaaS que querem **preço fixo em Reais (sem IOF)** e **estabilidade real em KVM NVMe**.

## Por que rodar essa stack em São Paulo em vez de EUA/Europa?

| Origem do Servidor | Latência média p/ SP | Webhooks Pix/WhatsApp | Fatura |
| :--- | :---: | :---: | :--- |
| **São Paulo (IX.br / You Secure)** | **~6,6 ms** | Estável (0% perda) | Fixa em R$ via Pix (sem IOF) |
| Miami (EUA) | ~135 ms | Atraso em TLS/WebSocket | Dólar + IOF |
| Alemanha / Finlândia (Europa) | ~215 ms | Quedas de QR Code / timeout | Euro + IOF |

## O que vem configurado neste repositório
- **n8n Self-Hosted** pronto para Queue Mode com Redis;
- **Evolution API v2** com persistência em PostgreSQL e cache Redis;
- **PostgreSQL 16 + Redis 7** com volumes persistentes;
- **Script de backup automático (`scripts/backup_s3.sh`)** enviando dumps do PostgreSQL e volumes para **Object Storage S3 compatível com Zero Egress** (`s3.yousecure.io` ou qualquer bucket AWS S3).

## Subida rápida (3 minutos)

```bash
git clone https://github.com/gabrielkemmer/yousecure-stack-brasil.git
cd yousecure-stack-brasil
cp .env.example .env
# Edite suas senhas e domínio no .env
docker compose up -d
```

## Dimensionamento recomendado (RAM / vCPU)
- **Até 2 instâncias WhatsApp + fluxos leves:** 4 GB RAM / 4 vCPUs ([VPS Básico Brasil](https://yousecure.io/vps-sao-paulo))
- **Produção (Evolution API + n8n Queue Mode + PostgreSQL + Redis):** 12 GB RAM / 6 vCPUs ([VPS para Evolution API](https://yousecure.io/vps-para-evolution-api) · [VPS para n8n](https://yousecure.io/vps-para-n8n))
- **Armazenamento de mídias e backups sem taxa de download:** [Storage S3 Brasil (Zero Egress)](https://yousecure.io/storage-s3-brasil)
- **Apps Next.js / FastAPI / Lovable via Git Push:** [Cloud PaaS Brasil](https://yousecure.io/paas)

## Licença
MIT — use, adapte e compartilhe livremente.

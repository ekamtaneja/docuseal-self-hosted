# 📝 Self-Hosted E-Signature Platform
### DocuSeal · DigitalOcean · Brevo · GoDaddy

> A fully self-hosted, production-ready e-signature solution deployed for an accounting firm — replacing expensive SaaS tools like DocuSign with an open-source stack at a fraction of the cost.

**Live at:** `https://sign.astraacc.com`

---

## Overview

This project involved end-to-end deployment of [DocuSeal](https://www.docuseal.co/) — an open-source e-signature platform — on a DigitalOcean VPS, connected to a custom domain with automatic HTTPS and transactional email delivery via Brevo. The result is a fully functional document signing workflow where clients receive a signing link by email, sign on any device, and the completed PDF is stored securely.

**Cost:** ~$4/month (vs. $25–$50+/month for DocuSign or HelloSign)

<table>
  <tr>
    <td><img width="1759" height="984" alt="DocuSeal dashboard" src="https://github.com/user-attachments/assets/001ca2be-d986-446b-85f3-e258b0652f99" /></td>
  </tr>
  <tr>
    <td align="center"><em>DocuSeal admin dashboard showing sent documents and signing status</em></td>
  </tr>
</table>

---

## Architecture

```
Client Browser
     │
     ▼
GoDaddy DNS (sign.astraacc.com → Droplet IP)
     │
     ▼
DigitalOcean Droplet (Ubuntu 24.04 LTS · SFO3)
     │
     └── Docker Compose
           ├── Caddy          → Reverse proxy + automatic SSL (Let's Encrypt)
           ├── DocuSeal App   → Rails-based e-signature application (port 3000)
           └── PostgreSQL     → Document, signature, and user data

Email Delivery:
DocuSeal App → Brevo SMTP Relay (port 2525) → Client Inbox
                    └── Domain authenticated via SPF/DKIM records in GoDaddy DNS
```

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Application | [DocuSeal](https://github.com/docusealco/docuseal) (open source) | E-signature platform |
| Containerization | Docker + Docker Compose | App orchestration |
| Reverse Proxy | Caddy | HTTPS termination + automatic SSL |
| SSL/TLS | Let's Encrypt (via Caddy) | Free auto-renewing certificates |
| Database | PostgreSQL 18 | Document and signature storage |
| VPS Hosting | DigitalOcean Droplet ($4/mo) | Server infrastructure |
| Email Delivery | Brevo SMTP Relay | Transactional email (signing invitations) |
| DNS / Domain | GoDaddy | A record routing + SPF/DKIM authentication |
| OS | Ubuntu 24.04 LTS | Server operating system |

---

## Deployment

### 1. Server Setup (DigitalOcean)

Provisioned a **512MB RAM / 1 vCPU / 10GB SSD** Droplet on Ubuntu 24.04 LTS in the SFO3 region.

After SSH-ing in, updated the system and installed Docker:

```bash
apt update && apt upgrade -y
curl -fsSL https://get.docker.com | sh
```

Added a 1GB swap file to buffer against memory spikes on the small instance:

```bash
fallocate -l 1G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 2. DocuSeal via Docker Compose

Created the app directory and pulled the official DocuSeal compose file:

```bash
mkdir /opt/docuseal && cd /opt/docuseal
curl -o docker-compose.yml https://raw.githubusercontent.com/docusealco/docuseal/master/docker-compose.yml
```

The `docker-compose.yml` spins up three services:

```yaml
services:
  app:
    image: docuseal/docuseal:latest
    ports:
      - 3000:3000
    volumes:
      - ./docuseal:/data/docuseal
    environment:
      - FORCE_SSL=${HOST}
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/docuseal

  postgres:
    image: postgres:18
    volumes:
      - './pg_data:/var/lib/postgresql/18/docker'
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: docuseal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s

  caddy:
    image: caddy:latest
    command: caddy reverse-proxy --from $HOST --to app:3000
    ports:
      - 80:80
      - 443:443
      - 443:443/udp
    volumes:
      - ./caddy:/data/caddy
    environment:
      - HOST=${HOST}
```

### 3. Domain + HTTPS (GoDaddy + Caddy)

Added an **A record** in GoDaddy DNS pointing `sign.astraacc.com` to the Droplet's public IP.

Set the `HOST` environment variable and brought the stack up:

```bash
echo "HOST=sign.astraacc.com" > .env
docker compose up -d
```

Caddy automatically obtained and installed a **Let's Encrypt SSL certificate** — no manual cert configuration required. DocuSeal became accessible at `https://sign.astraacc.com` within minutes.

<table>
  <tr>
    <td><img width="236" height="34" alt="SSL padlock" src="https://github.com/user-attachments/assets/bc9b47f1-1976-4d37-80d6-10fe16e445af" /></td>
  </tr>
  <tr>
    <td align="center"><em>Browser confirming HTTPS with a valid Let's Encrypt certificate on sign.astraacc.com</em></td>
  </tr>
</table>

### 4. Transactional Email (Brevo)

DigitalOcean blocks outbound SMTP on ports 25, 465, and 587 by default on all Droplets to prevent spam abuse. The workaround was routing email through **Brevo's SMTP relay on port 2525**, which is not blocked.

**Brevo configuration in DocuSeal:**

| Setting | Value |
|---------|-------|
| SMTP Host | `smtp-relay.brevo.com` |
| Port | `2525` |
| Authentication | Login |
| Security | None (STARTTLS auto-negotiated) |
| Username | Brevo SMTP login email |
| Password | Brevo-generated SMTP key |
| From Email | `avi@astraacc.com` |

**Domain authentication** was handled by connecting Brevo directly to GoDaddy via OAuth, which automatically added the required **SPF** and **DKIM TXT records** to the DNS zone. This authenticates Brevo as an authorized sender for `astraacc.com`, ensuring emails land in inboxes rather than spam.

Verified delivery end-to-end using `swaks` directly from the server before configuring DocuSeal:

```bash
apt install -y swaks
swaks --to test@gmail.com \
      --from avi@astraacc.com \
      --server smtp-relay.brevo.com \
      --port 2525 \
      --auth LOGIN \
      --auth-user YOUR_BREVO_LOGIN \
      --auth-password YOUR_SMTP_KEY \
      --tls
```

---

## How It Works (End-to-End Flow)

1. **Admin uploads a PDF** to the DocuSeal dashboard at `sign.astraacc.com`
2. **Signature fields are placed** on the document using the drag-and-drop editor
3. **Client email is entered** — DocuSeal sends a signing invitation via Brevo SMTP
4. **Client receives the email** and clicks the unique signing link (no account required)
5. **Client signs on any device** — drawing their signature with a mouse or finger
6. **DocuSeal stores the signed PDF** with a full audit trail (timestamps, IP, completion status)
7. **Admin downloads the completed document** from the dashboard

<table>
  <tr>
    <td><img width="700" alt="Document editor" src="https://github.com/user-attachments/assets/52c401b8-5be7-4010-a452-1ddb25694ea4" /></td>
    <td><img width="300" alt="Mobile signing view" src="https://github.com/user-attachments/assets/90ff2a80-3f9e-4b89-9362-1058e0c714da" /></td>
  </tr>
  <tr>
    <td align="center"><em>Document editor with signature fields</em></td>
    <td align="center"><em>Client signing on mobile</em></td>
  </tr>
</table>

<!-- 📸 SCREENSHOT: The signing invitation email in a client's inbox — shows the professional branded email coming from avi@astraacc.com with the signing link. -->

---

## Key Technical Challenges

**SMTP port blocking** — DigitalOcean restricts ports 25, 465, and 587 on all Droplets. Solved by routing through Brevo on port 2525 with auto-negotiated STARTTLS rather than explicit TLS.

**Email case sensitivity** — DocuSeal was rejecting emails silently because `Avi@AstraAcc.com` didn't match Brevo's registered sender `avi@astraacc.com`. Normalizing to lowercase resolved delivery.

**SSL with minimal config** — Rather than manually managing Nginx + Certbot, used Caddy's built-in automatic HTTPS which handles certificate issuance, renewal, and HTTPS redirection in a single command.

**Memory constraints** — The $4/mo Droplet only has 512MB RAM. Added a 1GB swap file to prevent OOM kills during Ruby garbage collection spikes in the DocuSeal Rails app.

---

## Why This Matters

| | DocuSign / HelloSign | This Setup |
|--|--|--|
| Monthly cost | $25–50+ | ~$4 |
| Signatures/month | Limited by plan | Unlimited |
| Data ownership | Vendor's servers | Your server |
| Customization | None | Full control |
| Setup complexity | Zero | Moderate |

For a small accounting firm processing dozens of engagement letters, tax authorization forms, and client agreements per month, the savings are significant while maintaining a fully professional client experience.

---

## Stack Summary

`Docker` · `Docker Compose` · `Ubuntu 24.04` · `Caddy` · `Let's Encrypt` · `PostgreSQL` · `DigitalOcean` · `Brevo SMTP` · `GoDaddy DNS` · `SPF/DKIM` · `SSH` · `Linux CLI`

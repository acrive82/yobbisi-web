# yobbisi-web

Landing page pubblica + Privacy Policy (GDPR) di Yobbisi.

Static HTML servito da Nginx in container Docker. Nessun framework, nessun JS runtime — solo HTML/CSS.

## Struttura

```
yobbisi-web/
├── Dockerfile             # nginx:1.27-alpine + COPY public/
├── nginx.conf             # config server (cache, security headers, /privacy alias)
├── docker-compose.yml     # smoke locale su http://localhost:3002
├── public/
│   ├── index.html         # landing
│   ├── privacy.html       # privacy policy 11 sezioni (GDPR REQ-006/REQ-027)
│   └── assets/
│       ├── css/style.css  # brand palette Yobbisi green
│       └── favicon.svg
└── README.md
```

## Smoke locale

```bash
docker compose up --build
# → http://localhost:3002
# → http://localhost:3002/privacy
# → http://localhost:3002/health (200 ok)
```

## Deploy droplet

Il container `yobbisi-web` viene avviato dal `docker-compose.yml` del droplet (vedi `yobbisi-backend/deploy/digitalocean/`) e proxato da Caddy esterno:

```caddy
# /etc/caddy/Caddyfile  (dev.yobbisi.com)
# Aggiungere alla fine del blocco dev.yobbisi.com, prima del `handle { respond 404 }`:
handle / {
    header X-Robots-Tag "index, follow"
    reverse_proxy localhost:3002
}
handle /privacy* {
    header X-Robots-Tag "index, follow"
    reverse_proxy localhost:3002
}
handle /assets/* {
    reverse_proxy localhost:3002
}
```

Poi:

```bash
ssh root@dev.yobbisi.com 'systemctl reload caddy && docker compose -f /opt/yobbisi/docker-compose.yml up -d yobbisi-web'
```

## Brand palette

Estratta da `yobbisi_app/lib/ui/theme.dart`:

| Var CSS | Hex | Uso |
|---|---|---|
| `--primary` | `#3F8F73` | Forest green primario |
| `--primary-deep` | `#27664F` | Hover/active stati |
| `--primary-soft` | `#DCE9DF` | Background tag/badge |
| `--primary-wash` | `#EDF3EE` | Background hero |
| `--bg` | `#F5F4EF` | Background pagina |
| `--surface` | `#FFFFFF` | Card / sezioni |
| `--text-primary` | `#1A1F1A` | Testo principale |
| `--text-secondary` | `#8E8A7F` | Testo secondario |

## TODO pre-prod

- [ ] Confermare dati legali sez. 1 (Titolare) e sez. 11 (Contatti) della privacy policy
- [ ] Configurare dominio `yobbisi.com` (oggi `dev.yobbisi.com`)
- [ ] Aggiungere screenshot prodotto / mockup hero (post-listing Play Store)
- [ ] Open Graph image dedicata (oggi assente)

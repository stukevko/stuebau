# Deployment: stuebau.kevko.studio

Anleitung für eine **zweite Website** auf einer bestehenden VM mit NGINX und Let's Encrypt SSL.

## Voraussetzungen

- VM mit NGINX läuft bereits (andere Seite ist online)
- SSH-Zugang zur VM
- DNS-Verwaltung für `kevko.studio`

---

## 1. DNS einrichten

Beim DNS-Provider einen **A-Record** anlegen:

| Typ | Name    | Wert          | TTL |
|-----|---------|---------------|-----|
| A   | `stuebau` | `<VM-IP>`   | 300 |

Ergebnis: `stuebau.kevko.studio` → deine VM-IP.

Prüfen (lokal):

```bash
dig +short stuebau.kevko.studio
```

---

## 2. Repository auf der VM klonen

```bash
ssh user@deine-vm-ip

# Verzeichnis anlegen
sudo mkdir -p /var/www/stuebau.kevko.studio
sudo chown -R $USER:$USER /var/www/stuebau.kevko.studio

# Repo klonen
cd /var/www/stuebau.kevko.studio
git clone git@github.com:stukevko/stuebau.git .

# Oder per HTTPS:
# git clone https://github.com/stukevko/stuebau.git .
```

---

## 3. NGINX Server-Block anlegen

Neue Config-Datei erstellen (bestehende Seite **nicht** überschreiben):

```bash
sudo nano /etc/nginx/sites-available/stuebau.kevko.studio
```

Inhalt:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name stuebau.kevko.studio;

    root /var/www/stuebau.kevko.studio;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Sicherheits-Header
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Logs (optional, eigene Dateien)
    access_log /var/log/nginx/stuebau.access.log;
    error_log  /var/log/nginx/stuebau.error.log;
}
```

Site aktivieren:

```bash
sudo ln -s /etc/nginx/sites-available/stuebau.kevko.studio /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

> **Hinweis:** Wenn deine bestehende Seite z. B. `kevko.studio` heißt, bleibt deren Config unverändert. NGINX bedient mehrere `server_name`-Blöcke parallel.

---

## 4. SSL mit Let's Encrypt (Certbot)

Falls Certbot noch nicht installiert:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Zertifikat für die neue Subdomain holen:

```bash
sudo certbot --nginx -d stuebau.kevko.studio
```

Certbot erweitert den Server-Block automatisch um HTTPS (Port 443) und leitet HTTP auf HTTPS um.

Test der Auto-Renewal:

```bash
sudo certbot renew --dry-run
```

---

## 5. Firewall prüfen

Ports 80 und 443 müssen offen sein:

```bash
sudo ufw status
# Falls nötig:
sudo ufw allow 'Nginx Full'
```

---

## 6. Updates deployen

Bei Änderungen am Code:

```bash
cd /var/www/stuebau.kevko.studio
git pull origin main
```

Kein Build-Schritt nötig — statische `index.html`.

---

## Troubleshooting

| Problem | Lösung |
|---------|--------|
| `502` / Seite nicht erreichbar | `sudo nginx -t` und `sudo systemctl status nginx` prüfen |
| SSL-Fehler | DNS propagiert? `dig stuebau.kevko.studio` |
| Falsche Seite wird angezeigt | `server_name` in der Config prüfen, ggf. Default-Server-Konflikt |
| Certbot schlägt fehl | Port 80 von außen erreichbar? A-Record korrekt? |

Logs:

```bash
sudo tail -f /var/log/nginx/stuebau.error.log
```

---

## Beispiel: Finale HTTPS-Config (nach Certbot)

Certbot ergänzt den Block etwa so:

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name stuebau.kevko.studio;

    ssl_certificate     /etc/letsencrypt/live/stuebau.kevko.studio/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/stuebau.kevko.studio/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    root /var/www/stuebau.kevko.studio;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    listen [::]:80;
    server_name stuebau.kevko.studio;
    return 301 https://$host$request_uri;
}
```

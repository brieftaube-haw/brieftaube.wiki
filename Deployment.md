
# Brieftaube – Deployment & Architektur

Diese Dokumentation beschreibt den vollständigen Deployment-Prozess des `brieftaube`-Projekts. Sie erklärt, wie die Docker-Container miteinander interagieren, wie der Nginx-Proxy arbeitet, und wie das automatische Deployment via GitHub Actions funktioniert.

---

## Komponentenüberblick

Das System besteht aus folgenden Containern:

| Service     | Beschreibung                                     | Exponierter Port |
|-------------|--------------------------------------------------|------------------|
| `mysql`     | MySQL 8.0 Datenbank                              | 3306 (intern)    |
| `app`       | Spring Boot Backend, ausgeliefert als `app.jar`  | 8080             |
| `proxy`     | Nginx + Angular-Frontend                          | 80               |

---

## Container-Interaktion

- Die Spring Boot Anwendung (`app`) kommuniziert mit der Datenbank (`mysql`) über den Hostnamen `mysql:3306` im internen Docker-Netzwerk.
- Der Nginx-Webserver im `proxy`-Container:
  - Bedient das gebaute Angular-Frontend statisch unter `/`
  - Leitet alle Requests an `/api/**` intern an das Backend weiter (`http://app:8080`)
- Alle Services befinden sich im selben `docker-compose` Netzwerk.

---

## Nginx-Konfiguration

Die Nginx-Konfigurationsdatei `brieftaube.conf` ist so konfiguriert, dass sie das Frontend ausliefert und API-Anfragen zum Spring Boot Backend weiterleitet:

```nginx
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}
```

---

## Docker Setup

### docker-compose.yml

Die `docker-compose.yml` Datei orchestriert alle drei Container. Sie baut die Images, verbindet sie im Netzwerk und sorgt für die Abhängigkeiten.

Die wichtigsten Punkte:

- `mysql` speichert Daten persistent mit einem Docker-Volume (`mysql_data`)
- `app` wartet auf eine gesunde Datenbankverbindung
- `proxy` wird zuletzt gestartet und hängt vom Backend ab

### Dockerfile für den Proxy

Der `Dockerfile.proxy` ist ein zweistufiger Build:

1. **Build**: Angular wird mit Node.js gebaut
2. **Deploy**: Das gebaute Frontend wird in ein Nginx-Image kopiert, Nginx wird mit `brieftaube.conf` konfiguriert

---

## GitHub Actions: Automatisiertes Deployment

Das Deployment wird automatisiert mit GitHub Actions ausgeführt, sobald ein Push auf den Branch `fVMproxy` erfolgt.

### Ablauf:

1. Repo und Frontend klonen
2. Spring Boot Backend mit Gradle bauen
3. Deployment-Verzeichnis vorbereiten
4. Deployment-Paket über zwei SSH-Hops zur Ziel-VM hochladen
5. Remote: Container stoppen, Images neu bauen und alles wieder hochfahren

### Wichtige Secrets

Folgende Secrets müssen in GitHub hinterlegt sein:

- `VM_HOST`: IP der Ziel-VM (z. B. `141.22.11.71`)
- `VM_USERNAME`: z. B. `guz`
- `SSH_PRIVATE_KEY`: SSH-Key mit Zugriff auf beide Server
- Proxy-Zwischenschritt via:
  - `proxy_host`: `usershell.informatik.haw-hamburg.de`
  - `proxy_username`: z. B. `infwax193`

---

## Deployment-Workflow

So läuft ein Deployment in der Praxis:

```bash
git push origin fVMproxy
```

→ GitHub Actions übernimmt:

- Code bauen
- Container konfigurieren
- Alles zur VM hochladen
- `docker compose up -d` remote ausführen

Kein manueller SSH-Login mehr notwendig.

---

## Architekturdiagramm (Textuell)

```plaintext
+------------------------+
|   Client Browser       |
+------------------------+
             |
             v
+------------------------+
|      Nginx Proxy       |  <- Container "proxy"
|  - Angular Frontend    |
|  - /api/ → Spring Boot |
+------------------------+
             |
             v
+------------------------+
|     Spring Boot App    |  <- Container "app"
|  - REST API + Logic    |
+------------------------+
             |
             v
+------------------------+
|       MySQL DB         |  <- Container "mysql"
+------------------------+
```

---

## Datenfluss

1. Der Client (Browser) sendet eine Anfrage an den Server (`http://<VM-IP>`)
2. Nginx empfängt die Anfrage:
   - Statische Inhalte (Frontend) werden direkt ausgeliefert
   - API-Anfragen (`/api/**`) werden an `app:8080` weitergeleitet
3. Die Spring Boot App verarbeitet die Anfrage:
   - Ggf. Kommunikation mit MySQL
4. Die Antwort geht den gleichen Weg zurück zum Client

---

## Zusammenfassung

- Alle Komponenten sind containerisiert und sauber voneinander getrennt
- Der Nginx-Proxy vereint Frontend-Auslieferung und API-Weiterleitung
- Die Spring Boot App kommuniziert direkt mit der MySQL-Datenbank
- GitHub Actions automatisieren den gesamten Build- und Deployment-Prozess
- Volle Kontrolle per Push auf `fVMproxy` ohne manuelle SSH-Logins

---
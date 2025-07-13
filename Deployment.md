# 📦 Brieftaube – Deployment & Architektur

Diese Dokumentation beschreibt den vollständigen Deployment-Prozess des `brieftaube`-Projekts. Sie erklärt, wie die Docker-Container miteinander interagieren, wie der Nginx-Proxy arbeitet, und wie das automatische Deployment via GitHub Actions funktioniert.

---

## 🔧 Komponentenüberblick

Das System besteht aus folgenden Containern, die durch `docker-compose` orchestriert werden:

| Service | Beschreibung | Exponierter Port |
| :--- | :--- | :--- |
| `mysql` | MySQL 8.0 Datenbank für die Persistenz. | `3306` (intern) |
| `app` | Spring Boot Backend, das die Geschäftslogik enthält. | `8080` (intern) |
| `proxy` | Nginx-Server, der als Reverse-Proxy und Webserver für das Frontend dient. | `80` (öffentlich) |

---

## 🔁 Container-Interaktion & Datenfluss

Der gesamte Datenverkehr wird durch den Nginx-Proxy gesteuert, der als einziger öffentlicher Einstiegspunkt dient.

1.  **Client-Anfrage:** Ein Benutzer greift über den Browser auf die IP-Adresse der VM zu (Port 80).
2.  **Nginx-Proxy:**
    * Handelt es sich um eine Anfrage für die Webseite (z.B. `/`), liefert Nginx die statischen HTML-, CSS- und JS-Dateien des Angular-Frontends aus.
    * Handelt es sich um eine API-Anfrage (z.B. `/api/chat/all`), leitet Nginx die Anfrage intern an den `app`-Container auf Port `8080` weiter.
3.  **Spring Boot App:**
    * Der `app`-Container empfängt die API-Anfrage, verarbeitet die Logik und kommuniziert bei Bedarf mit dem `mysql`-Container über dessen internen Hostnamen `mysql:3306`.
4.  **Antwort:** Die Antwort geht den umgekehrten Weg: von der App zum Proxy und vom Proxy zurück zum Browser des Benutzers.

```plaintext
+------------------------+
|   Client Browser       |
+------------------------+
             |
             v (Port 80)
+------------------------+
|      Nginx Proxy       |  <- Container "proxy"
|  - Angular Frontend    |
|  - /api/ → Spring Boot |
+------------------------+
             |
             v (Internes Docker-Netzwerk)
+------------------------+
|     Spring Boot App    |  <- Container "app"
|  - REST API + Logic    |
+------------------------+
             |
             v (Internes Docker-Netzwerk)
+------------------------+
|       MySQL DB         |  <- Container "mysql"
+------------------------+
```

---

## 📂 Nginx-Konfiguration (`brieftaube.conf`)

Diese Konfigurationsdatei definiert, wie der Nginx-Proxy Anfragen behandelt. Sie wird in den `proxy`-Container kopiert und ersetzt die Standardkonfiguration.

-   **`listen 80;`**: Horcht auf dem öffentlichen Port 80.
-   **`root /usr/share/nginx/html;`**: Definiert das Verzeichnis, aus dem die statischen Frontend-Dateien ausgeliefert werden.
-   **`location / { ... }`**: Stellt sicher, dass bei Anfragen an nicht existierende Pfade die `index.html` geladen wird, damit das Angular-Routing funktioniert (wichtig für SPAs).
-   **`location /api/ { ... }`**: Leitet alle Anfragen, die mit `/api/` beginnen, an den Backend-Service (`app`) auf Port `8080` weiter.

```nginx
server {
    listen 80;
    # listen [::]:80; # Listen on IPv6 as well, as the default config did

    server_name localhost; # Use your actual domain name if deployed publicly, otherwise localhost is fine

    # Set the root directory for serving static files.
    # This MUST match the destination in your Dockerfile.proxy's COPY command for frontend files.
    root /usr/share/nginx/html;

    # Define the default files to serve when a directory is requested.
    index index.html index.htm;

    # Handle requests for the frontend (Single Page Application - SPA).
    # If a file or directory isn't found, fall back to index.html to allow the SPA router to handle the route.
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy API requests to your Spring Boot backend service.
    # 'app' is the name of your backend service as defined in docker-compose.yml.
    # '8080' is the default port Spring Boot usually runs on.
    location /api/ {
        proxy_pass http://app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Optional: If you use WebSockets with Spring Boot (e.g., for STOMP),
    # uncomment and configure this section.
    # location /ws/ { # Adjust path if your WebSocket endpoint is different
    #     proxy_pass http://app:8080/;
    #     proxy_http_version 1.1;
    #     proxy_set_header Upgrade $http_upgrade;
    #     proxy_set_header Connection "upgrade";
    #     proxy_set_header Host $host;
    # }

    # Basic error pages (optional)
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}
```

---

## 🐳 Docker-Konfiguration

### docker-compose.yml

Die `docker-compose.yml` Datei ist das Herzstück der Orchestrierung. Sie definiert alle Services (`mysql`, `app`, `proxy`), deren Abhängigkeiten und wie sie miteinander vernetzt werden.

-   **`services: mysql:`**: Definiert den Datenbank-Container. Er verwendet ein offizielles MySQL-Image, exponiert Port 3306 (optional für externen Zugriff, z.B. mit Workbench) und speichert seine Daten persistent in einem Docker-Volume (`mysql_data`), damit sie bei einem Neustart nicht verloren gehen.
-   **`services: app:`**: Definiert den Backend-Container. Er wird aus dem lokalen `Dockerfile` gebaut. Wichtig ist hier `depends_on: mysql`, was sicherstellt, dass die Datenbank gestartet und fehlerfrei ist, bevor die App versucht, eine Verbindung herzustellen.
-   **`services: proxy:`**: Definiert den Nginx-Container. Er wird aus dem `Dockerfile.proxy` gebaut, exponiert als einziger Service den öffentlichen Port 80 und wartet auf den Start des `app`-Containers.

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql_chatdb
    ports:
      - "3306:3306"
    environment:
      MYSQL_DATABASE: chatdb
      MYSQL_USER: testuser
      MYSQL_PASSWORD: testpass
      MYSQL_ROOT_PASSWORD: rootpass
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  app:
    build: .
    container_name: brieftaube_app
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/chatdb?createDatabaseIfNotExist=true&serverTimezone=UTC
      SPRING_DATASOURCE_USERNAME: testuser
      SPRING_DATASOURCE_PASSWORD: testpass
    depends_on:
      mysql:
        condition: service_healthy # Wait for MySQL to be healthy before starting the app


  proxy:
    build:
      context: . # The build context is the root 'brieftaube' directory
      dockerfile: Dockerfile.proxy # Use the Dockerfile for the proxy service
    container_name: brieftaube_proxy
    ports:
      - "80:80"

    depends_on:
      - app # Now the proxy directly depends on the app, as it serves the frontend itself

volumes:
  mysql_data:
```

### Dockerfile für die Spring Boot App (`Dockerfile`)

Dieses Dockerfile ist sehr einfach, da das `.jar`-File bereits von der GitHub Actions-Pipeline gebaut wird. Seine einzige Aufgabe ist es, das fertige Artefakt in eine Java-Laufzeitumgebung zu packen.

-   **`FROM eclipse-temurin:17-jre-alpine`**: Verwendet ein minimales, sicheres Java-17-Image als Basis.
-   **`COPY app.jar .`**: Kopiert das zuvor gebaute `app.jar` in das Arbeitsverzeichnis des Containers.
-   **`ENTRYPOINT ["java", "-jar", "app.jar"]`**: Definiert den Befehl, der beim Starten des Containers ausgeführt wird, um die Anwendung zu starten.

```dockerfile
# Use a lightweight Java 17 runtime environment
FROM eclipse-temurin:17-jre-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy the pre-built app.jar from the build context into the container
COPY app.jar .

# Expose the port the Spring Boot application runs on
EXPOSE 8080

# The command to run the application when the container starts
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Dockerfile für den Proxy (`Dockerfile.proxy`)

Der `Dockerfile.proxy` ist ein zweistufiger Build (Multi-Stage Build). Dies ist eine effiziente Methode, um das finale Image klein zu halten, da die Build-Werkzeuge (Node.js) nicht im finalen Nginx-Image enthalten sein müssen.

-   **Stage 1: `frontend-builder`**
    -   **`FROM node:18-alpine`**: Startet mit einem Node.js-Image, um die Angular-Anwendung zu bauen.
    -   **`COPY ...`**: Kopiert den Frontend-Sourcecode in den Container.
    -   **`RUN npm install`**: Installiert alle notwendigen Frontend-Abhängigkeiten.
    -   **`RUN npm run build`**: Kompiliert die Angular-Anwendung. Das Ergebnis sind statische HTML-, CSS- und JavaScript-Dateien im `/app/dist`-Verzeichnis.

-   **Stage 2: Finales Nginx-Image**
    -   **`FROM nginx:alpine`**: Startet mit einem schlanken Nginx-Image.
    -   **`COPY brieftaube.conf ...`**: Kopiert Ihre Nginx-Konfiguration in den Container.
    -   **`COPY --from=frontend-builder ...`**: Kopiert **nur die gebauten statischen Dateien** aus der ersten Stufe (`frontend-builder`) in das Web-Root-Verzeichnis von Nginx. Die Node.js-Umgebung wird verworfen.

```dockerfile
# --- Stage 1: Build the frontend (using Node.js) ---
FROM node:18-alpine AS frontend-builder

WORKDIR /app

# Copy package.json and package-lock.json first
COPY pigeonhole_frontend/package.json ./
COPY pigeonhole_frontend/package-lock.json ./

RUN npm install --frozen-lockfile

# Copy the rest of the frontend source code
COPY pigeonhole_frontend/ .

# Build the frontend application
RUN npm run build


# --- Stage 2: Build the Nginx proxy image ---
FROM nginx:alpine

RUN rm /etc/nginx/conf.d/default.conf

COPY brieftaube.conf /etc/nginx/conf.d/brieftaube.conf

# Copy the built frontend static files from the 'frontend-builder' stage.
COPY --from=frontend-builder /app/dist/brieftaube/browser /usr/share/nginx/html

EXPOSE 80
```

---

## 🚀 GitHub Actions: Automatisiertes Deployment

Der gesamte Prozess wird durch die Workflow-Datei `.github/workflows/deploy.yml` gesteuert. Bei jedem Push auf den `fVMproxy`-Branch werden die folgenden Schritte automatisch ausgeführt:

1.  **Checkout Code**: Das Haupt-Repository und das `pigeonhole_frontend`-Submodul werden auf einen temporären Server (GitHub Runner) geklont.
2.  **Build Backend**: Das Spring Boot-Projekt wird mit `./gradlew build` kompiliert, wodurch die `app.jar`-Datei entsteht.
3.  **Prepare Package**: Alle für das Deployment notwendigen Dateien (`app.jar`, `docker-compose.yml`, `Dockerfile`, `Dockerfile.proxy`, `brieftaube.conf` und der gesamte `pigeonhole_frontend`-Ordner) werden in ein `deployment`-Verzeichnis auf dem Runner kopiert.
4.  **Copy to VM**: Das gesamte `deployment`-Verzeichnis wird sicher über einen Jump-Host (`usershell.informatik.haw-hamburg.de`) auf die Ziel-VM kopiert.
5.  **Deploy on VM**: Ein SSH-Befehl wird auf der Ziel-VM ausgeführt, der `docker compose` anweist, die alten Container zu stoppen, die neuen Images zu bauen und die gesamte Anwendung zu starten.

### Wichtige Secrets

Folgende Secrets müssen in GitHub hinterlegt sein:

* `VM_HOST`: IP der Ziel-VM (z. B. `141.22.11.71`)
* `VM_USERNAME`: z. B. `guz`
* `SSH_PRIVATE_KEY`: SSH-Key mit Zugriff auf beide Server
* Proxy-Zwischenschritt via:
    * `proxy_host`: `usershell.informatik.haw-hamburg.de`
    * `proxy_username`: z. B. `infwax193`

---

## 🧠 Zusammenfassung

-   Alle Komponenten sind containerisiert und sauber voneinander getrennt.
-   Der Nginx-Proxy vereint Frontend-Auslieferung und API-Weiterleitung.
-   Die Spring Boot App kommuniziert direkt mit der MySQL-Datenbank.
-   GitHub Actions automatisieren den gesamten Build- und Deployment-Prozess.
-   Volle Kontrolle per Push auf `fVMproxy` ohne manuelle SSH-Logins.

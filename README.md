# Self-hosted setup

Dit is mijn project voor DevOps. Alles draait in Docker Compose op één VPS bij Hetzner met Ubuntu 24.04. Traefik is de publieke ingang voor het webverkeer en regelt de HTTPS-certificaten. Authelia controleert de login voor de beschermde diensten. Memos en Photoview hebben daarnaast nog hun eigen login.

De Watchlist en PostgreSQL zijn ook aan Docker Compose toegevoegd. Die containers draaien, maar de Watchlist-app zelf is nog niet af. Ik heb hiervoor al de Dockerfile, `package.json` en de map `src/`. Er is nog geen `server.js` en ik heb ook nog geen HTML-, CSS- of JavaScript-frontend gemaakt. De Watchlist is dus voorlopig een onderdeel in opbouw.

## Om te bekijken

- Info en uitleg van de setup: https://info.devopsliamhitimana.xyz
- Beaver Habit Tracker: https://habits.devopsliamhitimana.xyz
- Photoview: https://photos.devopsliamhitimana.xyz
- Memos: https://notes.devopsliamhitimana.xyz
- Authelia-login: https://auth.devopsliamhitimana.xyz
- Watchlist: https://watchlist.devopsliamhitimana.xyz (container is toegevoegd, app is nog niet afgewerkt)

Voor Authelia is de gebruikersnaam `admin`. Het wachtwoord wordt apart via DigitAP meegedeeld en staat niet in deze repository. Memos en Photoview vragen na de Authelia-login ook nog om een eigen account.

## Diensten

- **Traefik** — ontvangt het webverkeer op poort 80 en 443 en stuurt bezoekers naar de juiste container. Het vraagt ook de Let's Encrypt-certificaten aan.
- **Authelia** — controleert of een bezoeker mag inloggen op de beschermde diensten.
- **Info** — een statische pagina met uitleg over mijn setup, gehost met Nginx.
- **Habits** — Beaver Habit Tracker om gewoontes bij te houden.
- **Photos** — Photoview om mijn foto's te bekijken. Deze dienst gebruikt MariaDB.
- **Notes** — Memos voor korte notities.
- **Watchlist** — mijn eigen Node.js-project. De Dockerfile, `package.json` en `src/`-map zijn aanwezig, maar de server en frontend moeten nog gemaakt worden.
- **PostgreSQL** — de database die voorzien is voor Watchlist. Ze heeft geen publieke poort.
- **Backup** — maakt volgens de ingestelde planning back-ups.

De publieke diensten zitten op het Docker-netwerk `proxy`. Alleen Traefik publiceert poorten op de VPS. De databases zijn niet rechtstreeks van buitenaf bereikbaar.

## Mappen

De hoofdconfiguratie staat in `docker-compose.yml`. De overige mappen bevatten de configuratie van Traefik en Authelia, de Watchlist-bestanden, de infopagina en de backupinstellingen.

```text
.
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── traefik/
│   └── config/
├── authelia/
│   ├── configuration.yml
│   ├── users_database.yml
│   └── secrets/              (niet in git)
├── watchlist-app/
│   ├── Dockerfile
│   ├── package.json
│   └── src/                  (app nog in opbouw)
├── static-page/
│   └── index.html
├── backup/
│   └── backup.env.example
└── photos/
```

## Zelf opzetten

Op een nieuwe VPS zet ik de omgeving als volgt op.

### 1. Server en domein

1. Gebruik een VPS met Ubuntu 24.04.
2. Laat de A-records voor `@`, `auth`, `info`, `habits`, `photos`, `notes` en `watchlist` naar het IP-adres van de VPS wijzen.
3. Log in met een gebruiker met sudo-rechten en een SSH-sleutel.
4. Open SSH, HTTP en HTTPS in de firewall:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

5. Installeer Docker:

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

Log daarna opnieuw in.

### 2. Project ophalen

```bash
git clone <URL-VAN-DE-REPO> ~/project
cd ~/project
```

Als er nog voorbeeldwaarden in de configuratie staan, vervang dan `yourdomain.be` door `devopsliamhitimana.xyz` in `docker-compose.yml`, `authelia/configuration.yml` en `static-page/index.html`.

### 3. Omgevingsvariabelen

```bash
cp .env.example .env
nano .env
```

Vul je domein, Let's Encrypt-e-mailadres en de databasegegevens in. Gebruik exact dezelfde variabelenamen als in `docker-compose.yml`. De echte waarden horen in `.env`; niet in `.env.example` of in Git.

### 4. Authelia instellen

Maak de drie secret-bestanden aan:

```bash
mkdir -p authelia/secrets
openssl rand -hex 64 > authelia/secrets/session_secret.txt
openssl rand -hex 64 > authelia/secrets/storage_encryption_key.txt
openssl rand -hex 64 > authelia/secrets/jwt_secret.txt
chmod 600 authelia/secrets/*.txt
```

Genereer een Argon2-hash voor je wachtwoord en zet die samen met je e-mailadres in `authelia/users_database.yml`:

```bash
docker run --rm authelia/authelia:4.39 authelia crypto hash generate argon2 --password 'KIES-EEN-WACHTWOORD'
```

Zet nooit het gewone wachtwoord in het YAML-bestand.

### 5. Back-upinstellingen

```bash
cp backup/backup.env.example backup/backup.env
nano backup/backup.env
```

Vul je Backblaze B2-bucket, endpoint, key ID, application key en een GPG-passphrase in. Bewaar die passphrase ook buiten de VPS. Zonder die waarde kan je een versleutelde back-up niet openen.

### 6. Starten

Maak de nodige mappen aan en controleer de Compose-configuratie:

```bash
mkdir -p photos backups/local
docker compose config
docker compose up -d --build
docker compose ps
```

Traefik kan pas certificaten aanvragen als DNS naar de VPS wijst en poort 80 bereikbaar is. De Watchlist-container staat ook in Compose, maar de app is nog niet bruikbaar zolang de servercode en frontend ontbreken.

## Secrets

`.env`, `backup/backup.env` en `authelia/secrets/` bevatten gevoelige gegevens en worden niet in Git opgeslagen. Alleen voorbeeldwaarden mogen in de repository staan. In `users_database.yml` staat de Authelia-wachtwoordhash, niet het gewone wachtwoord.

## Updaten

Ik haal updates op en start de containers opnieuw met:

```bash
git pull --ff-only
docker compose up -d --build
```

Er is geen CI/CD; ik doe dit manueel.

## Back-up

De backupcontainer is ingesteld op elke nacht om 03:00. De archieven worden lokaal in `backups/local` bewaard en naar een privé Backblaze B2-bucket gestuurd. Ze worden met GPG versleuteld en zeven dagen bewaard.

De huidige configuratie neemt habits, notes, de Photoview-database en de fotomap mee. PostgreSQL en Watchlist staan wel in Compose, maar de Watchlist-database zit nog niet in de back-up. Dat moet ik nog toevoegen en testen.

Een back-up handmatig starten:

```bash
docker compose exec backup backup
```

Een restore moet ik nog testen. Na het uitpakken controleer ik eerst de mappenstructuur en zet ik de gegevens terug in de juiste volumes.

**Restore-test:** [datum, gebruikte back-up en resultaat na het terugzetten]

## Een dienst toevoegen

1. Voeg de container en eventueel een volume toe aan `docker-compose.yml`.
2. Voeg bij een publieke dienst de Traefik-labels toe. De Authelia-middleware staat in de File provider en heet `authelia@file`.
3. Maak een A-record voor het subdomein.
4. Voeg de opslag toe aan de backupconfiguratie en vermeld de dienst op de infopagina.

## Beperkingen

- Authelia verstuurt geen mails. Meldingen, zoals die voor een wachtwoordreset, worden lokaal opgeslagen.
- Er is geen CI/CD; updaten gebeurt manueel.
- Er is één Authelia-gebruiker en dus geen uitgebreide rolverdeling.
- Memos en Photoview hebben naast Authelia nog een eigen login.
- De Watchlist is nog niet afgewerkt. De Dockerfile, `package.json` en `src/`-map zijn aanwezig, maar er is nog geen `server.js` of frontend.
- De PostgreSQL-database van Watchlist moet nog aan de backupconfiguratie toegevoegd en getest worden.

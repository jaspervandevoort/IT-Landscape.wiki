# 1. Docker in een notendop
## 1.1 Wat is docker?
Docker is een platform dat het mogelijk maakt om applicaties en hun benodigdheden te verpakken en te delen in containers. De bedoeling van containers is dat deze licht zijn en alles bevatten wat de applicatie nodig heeft om te werken (bijvoorbeeld: code, runtime, bibliotheken, …). Hierdoor voorkom je heel wat praktische problemen.

## 1.2 Historische context
Containerisatie (het verpakken van applicaties in een container) bestond al voordat Docker werd gelanceerd, maar was complex en niet toegankelijk voor de meeste ontwikkelaars. Docker bouwt vooral voort op Linux-technologie en zorgde aan de hand van eenvoudige tools ervoor dat containers veel meer gebruikt werden in softwareontwikkeling.

## 1.3 Huidige toepassingen
Docker wordt vandaag de dag heel erg veel gebruikt in het ontwikkelen van software en applicaties. Het biedt verschillende oplossingen voor problemen die vaak voorkomen bij ontwikkelaars.

Het belangrijkste voordeel is dat Docker het "het werkt op mijn machine" probleem oplost. Code die werkt op de computer van de ontwikkelaar, werkt nu ook op andere machines dankzij containers.

Docker wordt ook veel gebruikt voor microservices, kleine, onafhankelijke diensten die samen een applicatie vormen. Elke service draait in zijn eigen container, wat het beheer en onderhoud vereenvoudigt. Voor samenwerking betekent dit dat nieuwe ontwikkelaars direct kunnen beginnen werken zonder eerst hun ontwikkelomgeving op te moeten zetten.

# 2. Docker installeren
We beginnen natuurlijk met Docker te downloaden en de juiste versie te kiezen voor ons apparaat. In dit geval Windows.
<img width="468" height="486" alt="Screenshot 2025-08-07 154104" src="https://github.com/user-attachments/assets/82c20b07-c1d8-4ace-9f73-473512c4fe1d" />

We volgen de instructies van het installatie programma en Docker desktop opent automatisch.

<img width="1248" height="716" alt="Screenshot 2025-08-07 161749" src="https://github.com/user-attachments/assets/0e12b1f2-5396-459c-9ae2-b797d2108487" />

Wanneer ik alles geïnstalleerd heb krijg ik de error dat virtualisatie niet ondersteund wordt. Mijn oplossing was Windows up to date brengen en WSL via powershell te installeren. bron: https://learn.microsoft.com/en-us/windows/wsl/install

Wanneer alles geïnstalleerd is en werkt zoals het hoort krijgen we dit beeld te zien:
<img width="1263" height="714" alt="Screenshot 2025-08-07 184026" src="https://github.com/user-attachments/assets/85af016f-e6c1-4640-8795-6eab76da7018" />



# 3. Basis commando's



## 3.1 Basis commando's: images

### Docker build
Docker build maakt een Docker image (sjabloon voor de container) op basis van een Dockerfile.

**Parameters:**
- `-t, --tag`: geeft je image een naam
- `-f, --file`: gebruikt een andere dockerfile dan de standaard
- `-q, --quiet`: laat alleen de image ID als output zien
- `--no-cache`: bouwt opnieuw zonder gebruik te maken van de cache. Dit is handig als het builden van een image echt niet lukt, met --no-cache begin je van een schone lei

**Voorbeeld van gebruik:**
```bash
docker build -t first-project --no-cache .
```

### Docker Images
Toont alle Docker images die opgeslagen zijn op het systeem.

**Parameters:**
- `-a, --all`: toont ook tussenliggende images (uitleg: bij elke stap in een Dockerfile maakt Docker een nieuwe laag. Deze lagen worden opgeslagen als aparte tussenliggende images)
- `-q, --quiet`: toont alleen image ID's
- `--filter`: filtert images op criteria

**Voorbeeld van gebruik:**
```bash
docker images -a -q
```

### Docker rmi
Verwijdert docker images van het systeem.

**Parameters:**
- `-f, --force`: forceert het verwijderen van een image ook al draaien er nog containers

**Voorbeeld van gebruik:**
```bash
docker rmi -f <image-naam-of-id>
```

### Docker image prune
Ruimt ongebruikte images van je systeem op.

**Parameters:**
- `-a, --all`: verwijdert alle ongebruikte images
- `-f, --force`: vraagt geen bevestiging aan de gebruiker
- `--filter`: verwijdert enkel images die voldoen aan een criteria

### Docker info
Toont info over je Docker installatie en systeem.

## 3.2 Basis commando's: Containers

### Docker run
Start een nieuwe container.

**Parameters:**
- `-d, --detach`: zorgt ervoor dat de container in de achtergrond opgestart wordt
- `-p, --publish`: kent een port toe aan de container
- `-it`: start de container interactief op met een terminal
- `--name`: geeft een naam aan de container

**Voorbeeld van gebruik:**
```bash
docker run -d -p 8080:80 --name my-nginx nginx
```

### Docker start
Start een gestopte container.

**Voorbeeld van gebruik:**
```bash
docker start <container-naam-of-id>
```

### Docker stop
Stopt een draaiende container.

**Voorbeeld van gebruik:**
```bash
docker stop <container-naam-of-id>
```

### Docker restart
Herstart een container.

**Voorbeeld van gebruik:**
```bash
docker restart <container-naam-of-id>
```

### Docker kill
Forceert een container om te stoppen.

**Voorbeeld van gebruik:**
```bash
docker kill <container-naam-of-id>
```

### Docker ps
Toont draaiende containers.

**Parameters:**
- `-a, --all`: laat alle containers zien, ook degene die gestopt zijn
- `-q, --quiet`: laat alleen container ID's zien
- `-f, --filter`: filtert de containers

**Voorbeeld van gebruik:**
```bash
docker ps -a
```

### Docker logs
Laat de logs/output van een container zien.

**Parameters:**
- `-f, --follow`: laat de logs zien in real time
- `--tail <aantal>`: laat de laatste aantal regels zien aan de hand van het getal dat je meegeeft

**Voorbeeld van gebruik:**
```bash
docker logs -f --tail 50 <container-naam-of-id>
```

### Docker exec
Voert commando's uit in een draaiende container.

**Voorbeeld van gebruik:**
```bash
docker exec -it <container-naam-of-id> /bin/bash
```

### Docker rm
Verwijdert containers.

**Parameters:**
- `-f, --force`: forceert het verwijderen van een draaiende container

**Voorbeeld van gebruik:**
```bash
docker rm -f <container-naam-of-id>
```

### Docker inspect
Geeft gedetailleerde informatie over een container.

**Voorbeeld van gebruik:**
```bash
docker inspect <container-naam-of-id>
```

# 4. Dockerfile

## 4.1 Wat is een Dockerfile?
Een Dockerfile is een tekstbestand dat een blauwdruk vormt voor het bouwen van een Docker image. Deze gebruiken we om onze container te maken. In zo'n Dockerfile staan instructies voor het opzetten van de omgeving, het bouwen van de applicatie en het maken van een image om de applicatie uit te voeren in een container.

## 4.2 Voorbeeld Dockerfile
Als voorbeeld ga ik een eenvoudige applicatie maken die "Hello World" weergeeft op het scherm. Dit doe ik aan de hand van een simpel HTML-bestand voor de tekst en een CSS-bestand om het geheel wat fraaier te maken.

Mijn Dockerfile ziet er als volgt uit:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
COPY style.css /usr/share/nginx/html/
EXPOSE 80
```

### FROM
From is de basis van een dockerfile, het specificeert de basis image waarop de container gebouwd wordt. Ik gebruik in dit geval nginx omdat het een simpele webserver is, perfect voor dit voorbeeld!

```dockerfile
FROM nginx:alpine
```

### COPY
Op de locatie waar ik mijn Dockerfile bouw, staat een HTML- en CSS bestand zodat onze website effectief iets laat zien. Deze laat ik kopiëren van mijn computer naar de container. De bestemming van deze bestanden is de standaard webroot van Nginx. Hierdoor worden deze bestanden automatisch getoond door de webserver.

```dockerfile
COPY index.html /usr/share/nginx/html/
COPY style.css /usr/share/nginx/html/
```

### EXPOSE
EXPOSE is momenteel niet broodnodig voor onze applicatie. Het opent een interne poort in de container voor wanneer we meerdere containers in hetzelfde Docker netwerk hebben, zodat ze via deze poort kunnen communiceren.

```dockerfile
EXPOSE 80
```

# 5. Docker Compose
## 5.1 Wat is Docker Compose
Docker Compose is een tool die je gebruikt wanneer een applicatie meerdere containers nodig heeft. Bijvoorbeeld een applicatie die een database nodig heeft. Docker Compose is altijd een YAML bestand, waaruit dan de benodigde containers worden uitgevoerd.
Hierdoor zijn alle nodige containers op hetzelfde netwerk (waardoor ze met elkaar kunnen communiceren) en heb je maar 1 commando nodig om alles op te starten.

Stel je voor dat je een webapplicatie hebt die bestaat uit:
- Een webserver (b.v.: nginx)
- Een backend API (b.v.: Node.js)
- Een database (b.v.: PostgreSQL)

Met Docker Compose kun je al deze services definiëren in één bestand en ze samen laten samenwerken als één applicatie.

## 5.2 Waarom Docker Compose gebruiken?
Het maken van een applicatie die meerder containers en hun services gebruikt is niet evident. Docker Compose lost hier heel veel problemen op.

**Eenvoudige opstart** In plaats van meerdere keren `docker run` uit te voeren, kan je nu alles opstarten met `docker-compose up`

**Afhankelijkheden** Je kan in een docker-compose bestand de volgorde van opstarten voor de verschillende services bepalen. Dit zorgt ervoor dat een service niet opstart voordat alles wat ie nodig heeft is opgestart.

**Netwerk automatisering** Normaal gezien kunnen containers niet communiceren met elkaar. Als de containers in een zelfde netwerk zitten kan dit wel. Docker Compose maakt automatisch een netwerk aan, waar de benodigde containers met elkaar communiceren

## 5.3 Voorbeeld Docker Compose bestand
Laten we een praktisch voorbeeld bekijken van een eenvoudige blog applicatie met een database:

Mijn docker-compose.yml ziet er als volgt uit:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./website:/usr/share/nginx/html
    depends_on:
      - api

  api:
    image: node:16-alpine
    working_dir: /app
    volumes:
      - ./api:/app
    command: npm start
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/blogdb
    depends_on:
      - db

  db:
    image: postgres:13
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=blogdb
    volumes:
      - blog_data:/var/lib/postgresql/data

volumes:
  blog_data:
```

### version
Specificeert welke versie van de Docker Compose syntax wordt gebruikt. Versie 3.8 is een stabiele en veel gebruikte versie.

```yaml
version: '3.8'
```

### services
Hier definieer je alle containers die onderdeel zijn van je applicatie. Elke service wordt een aparte container.

### web service
Dit is onze webserver die gebruik maakt van nginx. De service draait op poort 8080 en koppelt lokale bestanden aan de container. Door `depends_on` wacht deze service tot de API service beschikbaar is.

```yaml
web:
  image: nginx:alpine
  ports:
    - "8080:80"
  volumes:
    - ./website:/usr/share/nginx/html
  depends_on:
    - api
```

### api service
Dit is onze backend API die draait op Node.js. De service koppelt lokale code aan de container en stelt omgevingsvariabelen in voor de database connectie.

```yaml
api:
  image: node:16-alpine
  working_dir: /app
  volumes:
    - ./api:/app
  command: npm start
  environment:
    - DATABASE_URL=postgresql://user:password@db:5432/blogdb
  depends_on:
    - db
```

### db service
Dit is onze PostgreSQL database. De service stelt credentials in via omgevingsvariabelen en gebruikt een named volume voor persistente data opslag.

```yaml
db:
  image: postgres:13
  environment:
    - POSTGRES_USER=user
    - POSTGRES_PASSWORD=password
    - POSTGRES_DB=blogdb
  volumes:
    - blog_data:/var/lib/postgresql/data
```

### volumes
Definieert named volumes die data persistent opslaan, zelfs als containers worden verwijderd. Dit zorgt ervoor dat je database data behouden blijft.

```yaml
volumes:
  blog_data:
```


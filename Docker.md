# 1. Docker in een notendop
## 1.1 Wat is docker?
Docker is een platform dat het mogelijk maakt om applicaties en hun benodigdheden te verpakken en te delen in containers. De bedoeling van containers is dat deze licht zijn en alles bevatten wat de applicatie nodig heeft om te werken (bijvoorbeeld: code, runtime, bibliotheken, …). Hierdoor voorkom je heel wat praktische problemen.

## 1.2 Historische context
Containerisatie (het verpakken van applicaties in een container) bestond al voordat Docker werd gelanceerd, maar was complex en niet toegankelijk voor de meeste ontwikkelaars. Docker bouwt vooral voort op Linux-technologie en zorgde aan de hand van eenvoudige tools ervoor dat containers veel meer gebruikt werden in softwareontwikkeling.

## 1.3 Huidige toepassingen
Docker wordt vandaag de dag heel erg veel gebruikt in het ontwikkelen van software en applicaties. Het biedt verschillende oplossingen voor problemen die vaak voorkomen bij ontwikkelaars.

# 2. Docker installeren
TBD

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
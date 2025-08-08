# 1. Docker in een notendop

## 1.1 Wat is docker?
Docker is een platform dat het mogelijk maakt om applicaties en hun benodigdheden te verpakken en te delen in containers. De bedoeling van containers is dat deze licht zijn en alles bevatten wat de applicatie nodig heeft om te werken (bijvoorbeeld: code, runtime, bibliotheken, …). Hierdoor voorkom je heel wat praktische problemen.

## 1.2 Historische context
Containerisatie (het verpakken van applicaties in een container) bestond al voordat Docker werd gelanceerd, maar was complex en niet toegankelijk voor de meeste ontwikkelaars. Docker bouwt vooral voort op Linux-technologie en zorgde aan de hand van eenvoudige tools ervoor dat containers veel meer gebruikt worden in softwareontwikkeling.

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
- `-f, --file`: gebruikt een andere dockerfile dan de standaard (?)
- `-q, --quiet`: laat alleen de image ID als output zien
- `--no-cahce`: bouwt opnieuw zonder gebruik te maken van de cache. Dit is handig als het builden van een image echt niet lukt, met --no-cache begin je van een schone lei.

**Voorbeeld van gebruik**
`docker build -t first-project --no-cache .`

### Docker Images
Toont alle Docker images die opgeslagen zijn op het systeem
> **-a of --all** toont ook tussenliggende images. (uitleg: bij elke stap in een Dockerfile maakt Docker een nieuwe laag. Deze lagen worden opgeslagen als aparte tussenliggende images)

> **-q of --quiet** toont alleen image ID's.

> **--filter** filtert images op criteria.

**Voorbeeld van gebruik**
`docker images -a -q`

### Docker rmi
Verwijdert docker images van het systeem.
> **-f of --force** forceert het verwijderen van een image ook al draaien er nog containers.


**Voorbeeld van gebruik**
`docker rmi -f`

### Docker image prune
Ruimt ongebruikte images van je systeem op.
> **-a of --all** voor alle ongebruikte images te verwijderen.

> **-f of --force** vraagt geen bevestiging aan de gebruiker.

> **--filter** verwijdert enkel images die voldoen aan een criteria.

**Voorbeeld van gebruik**
`docker rmi -f <image-naam-of-id>`

### Docker info
Toont info over je Docker installatie en systeem

## 3.2 Basis commando's: Containers


# 1. Wat is MongoDB

MongoDB is een populaire NoSQL-database die, in plaats van relationele tabellen, document-georiënteerd is. Praktisch wil dit zeggen dat data wordt opgeslagen in JSON-achtige documenten. Wat bijzonder is hieraan is dat velden en datastructuren kunnen verschillen van document tot document. 


NoSQL wil niet zeggen dat er geen SQL is, maar eerder "Not Only SQL". Dit heeft als voordeel dat we grote volumes ongestructureerde data kunnen verwerken. Hiernaast biedt het ook flexibiliteit bij het modelleren van data. 


Enkele praktische toepassingen hiervan zijn:

* Online webshops hebben meestal een variatie aan aangeboden producten, maar niet alle producten hebben dezelfde eigenschappen (Een kledingstuk heeft maten S, M of L, terwijl juwelen bijvoorbeeld aangeven van hoeveel karaat goud ze gemaakt zijn.)


* Blogs of dergelijke sites die gebruik maken van een CMS bevatten ook meerdere soorten media waarbij het heel handig is dat niet elke soort media dezelfde attributen hoeft te hebben.

# 2. Stappenplan installatie MongoDB
**opmerking:** aangezien dat we in het gedeelte over Docker en over CMS heb ik de basis van een docker-compose uitgelegd en ga ik dat hier nu niet doen. speciale zaken vermeld ik natuurlijk wel.

## 2.1: Docker-Compose
```yml
services:
    mongo:
        image: mongo:latest
        container_name: my-mongo
        ports:
            - "27017:27017"
        volumes:
            - ./data:/data/db
    mongo-express:
        image: mongo-express
        container_name: my-mongo-express
        ports:
            - "8081:8081"
        environment:
            - ME_CONFIG_MONGODB_SERVER=mongo

```


Hier zie je dat we de laatste versie van mongoDB gebruiken en als beheerssoftware mongo-express gebruiken. Als het bestand klaar is gebruiken we
`docker-compose up`
om de container op te starten.

## 2.2 MongoExpress


MongoExpress is een webbased platform dat we gebruiken om onze mongo database te beheren. wanneer we voor het eerst inloggen word er on eens een gebruiker en wachtwoord gevraagd. Deze zijn admin als username en pass als wachtwoord. We hebben deze niet zelf ingesteld maar deze komen default bij de image.

Hierna krijgen we dit scherm, de interface van Mongo Express:
<img width="1172" height="938" alt="Screenshot 2025-08-17 212438" src="https://github.com/user-attachments/assets/9718f0d4-330d-48b2-8038-e18e72bb351c" />

# 3. Beheer van MongoDB via Docker

Een groot voordeel van Docker is dat we onze MongoDB-container makkelijk kunnen beheren zonder dat we manueel allerlei configuraties moeten aanpassen. Enkele nuttige commando’s:
#### **Check of containers draaien:**
```bash
docker ps
# of specifiek voor je compose setup:
docker-compose ps
```

#### **Logs bekijken:**
```bash
# Alle logs van MongoDB
docker logs my-mongo

# Real-time logs volgen
docker logs -f my-mongo

# Logs van Mongo Express
docker logs my-mongo-express

# Via docker-compose
docker-compose logs mongo
docker-compose logs mongo-express
```

#### **Container stoppen en starten:**
```bash
# Individuele containers
docker stop my-mongo
docker start my-mongo

# Via docker-compose (aanbevolen)
docker-compose stop
docker-compose start

# Herstart specifieke service
docker-compose restart mongo
```
#### **Volume en Image Management:**
```bash
# Bekijk volumes
docker volume ls

# Volume details
docker volume inspect mongodb_data

# Verwijder ongebruikte volumes
docker volume prune

# Bekijk images
docker images

# Pull laatste versie
docker-compose pull
```

# 4. Beheer van MongoDB in MongoExpress
We kunnen met Mongo Express verschillende dingen aan onze databank aanpassen. 

## 4.1 Maken van een databank
Om te beginnen kunnen we heel makkelijk een database toevoegen door de naam in te typen en op "Create Database" te drukken.

**Opmerking:** Database namen mogen niet langer zijn dan 64 tekens, leeg of de symbolen /. "$*<>:|? bevatten.

Ik heb voor dit voorbeel een database met als naam "schoenen" gemaakt. We kunnen deze nu bekijken met "View" of verwijderen met "Del".
<img width="1172" height="938" alt="Screenshot 2025-08-17 212438" src="https://github.com/user-attachments/assets/8afe1439-46b2-4e97-8248-85bf9b7ae887" />

Wanneer we op view klikken krijgen we statistieken te zien over onze database. We ook data ex- en importeren. Wij gaan een collectie toevoegen aan onze database (Een **Collectie** (Collection) in MongoDB is het equivalent van een tabel in een relationele database.).  Dit proces lijkt heel erg op het maken van een database. We vullen een naam in en drukken op "Create Collection".

## 4.2 Beheren van een collectie
<img width="1034" height="833" alt="Screenshot 2025-08-17 221207" src="https://github.com/user-attachments/assets/aa940b5e-7b14-42a2-9646-06fd66d9268d" />

Nu zien we de statistieken van onze collectie. We kunnen op dit scherm heel wat doen, ik leg de belangrijkste zaken uit.

We kunnen een nieuw document of index maken voor onze collectie. 

 - Een **Document** is de basiseenheid van data in MongoDB, vergelijkbaar met een rij in een SQL-database. 
 - Een **Index** is een datastructuur die de zoeksnelheid in een collectie drastisch verbetert.

Via **Rename Collection** kunnen we de naam van onze collectie aanpassen.
De huidige naam is "sportschoenen" en in het tekstveld kun je een nieuwe naam invoeren. De "Rename" knop voert de naamswijziging uit
## 4.3 Tools Sectie

**Export opties:**

-   **Export Standard** - Exporteert data in standaardformaat
-   **Export –jsonArray** - Exporteert als JSON array
-   **Export –csv** - Exporteert als CSV-bestand

**Andere tools:**

-   **Reindex** - Herbouwt de indexen van de collectie
-   **Import –mongoexport json** - Importeert JSON data
-   **Compact** - Optimaliseert de opslagruimte
-   **Delete** - Verwijdert de hele collectie

# 5. Geavanceerd beheer

Tot nu toe hebben we vooral gekeken naar het opzetten en beheren van MongoDB en Mongo Express. In de praktijk wil je er natuurlijk ook voor zorgen dat je data niet verloren gaat en dat je kan opschalen als je database groter wordt of meer gebruikers moet aankunnen.

## 5.1 Persistente opslag met Docker Volumes

Wanneer je een container verwijdert of herstart, verdwijnt standaard ook alle data. Dat willen we uiteraard niet voor een database. Daarom hebben we in onze `docker-compose.yml` dit stukje toegevoegd:

```yml
volumes:
    - ./data:/data/db

```

Hierdoor wordt alle data opgeslagen in de map ./data op je hostmachine. Zelfs als de container crasht of wordt verwijderd, blijft de data bewaard.
## 5.2 Back-ups maken

Een basis back-up maken kan rechtstreeks via de MongoDB container met het commando mongodump.
```bash
docker exec my-mongo mongodump --out /data/backup
```
De back-up wordt in je volume (./data/backup) geplaatst.

Herstellen doe je met mongorestore:
```bash
docker exec my-mongo mongorestore /data/backup
```

Dit is een eenvoudige manier om back-ups te nemen. Dit is ideaal voor testen of kleinere projecten.

## 5.3 Schaalbaarheid

MongoDB is ontworpen om makkelijk te schalen:

* Verticaal schalen: meer CPU/geheugen geven aan je container (via Docker instellingen).

* Horizontaal schalen: meerdere MongoDB-instances draaien. Dit gebeurt meestal via replica sets (voor hoge beschikbaarheid) of sharding (voor grote datasets).

In Docker Compose kan je bijvoorbeeld meerdere containers definiëren, maar in echte productie wordt dit vaak gedaan via Kubernetes of cloudproviders. Voor ons project is het belangrijkste om te begrijpen dat MongoDB schaalbaar is en eenvoudig kan meegroeien met de noden van de applicatie.
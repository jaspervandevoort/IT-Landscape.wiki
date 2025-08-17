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


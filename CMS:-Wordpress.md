# 1. WordPress inleiding
## 1.1 Waarom WordPress?
Ik heb WordPress gekozen als CMS voor deze opdracht. WordPress is de meest populaire CMS op het moment dat ik aan het schrijven ben. (Waarschijnlijk gaat dit lang erna nog het geval zijn.) Ik wilde dan meteen kijken waarom WordPress de meest gebruikte CMS is, is het omdat het gebruiksvriendelijk is of omdat het heel diepgaand is? Daar hoop ik hierna achter te komen.

Het handige aan WordPress en de editor die erbij komt is dat het op het "What You See Is What You Get" (ook wel bekend als de afkorting WYSIWYG) principe werkt. Dit wil zeggen dat er direct getoond wordt hoe content op jouw website eruit ziet. Je kan ook externe editors gebruiken maar dat ga ik niet doen. Achterliggend gebruikt WordPress vooral PHP voor Back-End. Voor de frontend wordt CSS, HTML en Javascript gebruikt. En tot slot voor de data wordt een MySQL Database gebruikt, al zou MariaDB ook ondersteund worden.

## 1.2 Voorbeelden van sites gemaakt met WordPress
Een aantal voorbeelden van populaire sites die ook met WordPress zijn gemaakt zijn:
* BBC America (www.bbcamerica.com/)
* de blog van het witte huis (www.whitehouse.gov/blog)
* de TED Blog ([www.blog.ted.com](http://www.blog.ted.com/))

# 2. WordPress installeren
## 2.1 Stap 1: een projectmap aanmaken
De opstart van een WordPress-omgeving in Docker is vrij makkelijk, beginnen we bij het begin. Ik maak een projectmap via de terminal van Docker. Dit kan ook handmatig met Verkenner op Windows, zolang we maar een plaats hebben waar alles opgeslagen wordt. Ik maak een projectmap met de volgende commando's:

```bash
mkdir wordpress-docker
cd wordpress-docker
```

## 2.2 Docker-compose aanmaken
Wat een Docker Compose-bestand is, is eerder al aan bod gekomen, dus ga ik alleen dieper in op enkele onderdelen van het bestand. Ik kies ervoor om deze te maken met Visual Studio Code maar eender welke tekst editor is prima. Mijn bestand ziet er zo uit:

```yaml
services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db_data:/var/lib/mysql

volumes:
  wordpress_data:
  db_data:
```

## 2.3 Stap 3: Containers starten
Normaal gezien zitten we in de juiste projectmap en klopt onze docker-compose.yml file ook. Er is natuurlijk maar 1 manier om hier achter te komen en dat is door onze containers op te starten!

Dit doen we met docker-compose up

Belangrijk: voor een eerste keer opstarten is dit commando handig, je gaat alle logs van zowel WordPress en MySQL live zien in de terminal en kan zo direct eventuele foutmeldingen zien. Zodra de containers runnen is het geen slecht idee om -d eraan toe te voegen zodat deze processen in de achtergrond verlopen.

Krijgen we het volgende beeld in de terminal:
<img width="1472" height="395" alt="Screenshot 2025-08-08 211031" src="https://github.com/user-attachments/assets/b2e7bafc-bdda-4071-b431-65b8c48a8ea0" />

Dit laten we even draaien tot we een bevestiging krijgen dat alles goed werkt of er iets fout loopt.

Normaal na een tweetal minuutjes kunnen we nu naar localhost:8080 en krijgen we het volgende scherm:
<img width="544" height="733" alt="Screenshot 2025-08-08 211258" src="https://github.com/user-attachments/assets/7780c664-80de-48ae-8220-38ca51587fd3" />

Als dit gelukt is kunnen we verder.

## 2.4 Stap 4: Instellen van WordPress
We beginnen natuurlijk met een taal te kiezen; mijn keuze gaat naar het Nederlands.

Hierna krijgen we een welkomstscherm waar we de benodigde informatie moeten invullen.

<img width="785" height="849" alt="Screenshot 2025-08-08 211503" src="https://github.com/user-attachments/assets/560b5f6b-11b7-48c8-986e-183c5ab99c7a" />

Als alles ingevuld is klikken we hierna op WordPress installeren. We krijgen dan het volgende scherm te zien en weten dat de installatie succesvol is.

<img width="751" height="419" alt="Screenshot 2025-08-08 211538" src="https://github.com/user-attachments/assets/eaaa558d-3e77-4255-9bf4-197617d72465" />

# 3. Het maken van een CV op WordPress

Wanneer we ingelogd zijn op WordPress zien we dit scherm:

<img width="1690" height="523" alt="Screenshot 2025-08-08 214305" src="https://github.com/user-attachments/assets/2c9d9ad4-ca81-4ae0-8de9-2612a0b8e886" />

We klikken op pagina's om een overzicht te krijgen van welke pagina's onze WordPress site momenteel heeft. Daarna kiezen we pagina toevoegen. We krijgen een selectie aan patronen die door WordPress worden aangeboden. Ik kies voor het patroon "Cv/Bio" omdat dit perfect uitkomt voor de opdracht.

<img width="1782" height="831" alt="Screenshot 2025-08-08 211727" src="https://github.com/user-attachments/assets/7649b353-fa03-429e-90d6-181870e060e8" />

Nadat ik de foto's heb aangepast en de tekst ook krijg ik dit resultaat:
<img width="963" height="843" alt="Screenshot 2025-08-08 214027" src="https://github.com/user-attachments/assets/6f046d52-aaed-4057-a3d1-fcee79123db1" />

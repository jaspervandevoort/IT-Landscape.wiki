# 1. Wordpress inleiding
## 1.1 Waarom Wordpress?
Ik heb wordpress gekozen als CMS voor deze opdracht. Wordpress is de meest populaire CMS op het moment dat ik aan het schrijven ben. (Waarschijnlijk gaat dit lang erna nog het geval zijn.) Ik wou dan ineens kijken waarom Wordpress de meest gebruikte CMS is, is het omdat het gebruiksvriendelijk is of omdat het heel diepgaand is? Daar hoop ik hierna achter te komen.

Het handige aan wordpress en de editor die er bij komt is dat het op het “What You See Is What You Get” (ook wel gekend als de afkorting WYSIWYG). Dit wil zeggen dat er direct getoond wordt hoe content op jouw website eruit ziet. Je kan ook externe editors gebruiken maar dat ga ik niet doen. Achterliggend gebruikt Wordpress vooral PHP voor Back-End. Voor de Front end wordt CSS, HTML en Javascript gebruikt. En tot slot voor de data wordt een MySQL Database gebruikt, al zou MariaDB ook ondersteund worden.

## 1.2 Voorbeelden van sites gemaakt met Wordpress
Een aantal voorbeelden van populaire sites die ook met Wordpress zijn gemaakt zijn:
* BBC America (www.bbcamerica.com/)
* de blog van het witte huis (www.whitehouse.gov/blog)
* de TED Blog ([www.blog.ted.com](http://www.blog.ted.com/))

# 2. Wordpress installeren
## 2.1 Stap 1: een projectmap aanmaken
De opstart van een wordpress omgeving in Docker is vrij makkelijk we beginnen bij het begin. Ik maak een projectmap via de terminal van Docker. Dit kan ook handmatig met Verkenner op windows, zolang we maar een plaats hebben waar alles opgeslagen wordt. Ik maak een projectmap met de volgende commando's:

```bash
mkdir wordpress-docker
cd wordpress-docker
```

## 2.2 Docker-compose aanmaken
Wat een Docker compose bestand is eerder al aan bod gekomen, dus ga ik enkel verdiepen op enkel stukken van het bestand. Ik kies ervoor om deze te maken met Visual Studio Code maar eender welke tekst editor is prima. Mijn bestand ziet er zo uit:


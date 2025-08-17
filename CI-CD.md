# 1. CI/CD Pipeline
## 1.1 Wat is CI/CD?

Continuous Integration en Continuous Deployment (CI/CD) zijn manieren van van softwareontwikkeling die vandaag de dag veel gebruikt worden. Bij Continuous Integration wordt gewijzigde code automatisch getest en gebuild in een gedeelde repository. 

Continous Deployment is dan weer het automatisch deployen van wijzigingen nadat ze tests hebben doorstaan.

De voordelen hier van zijn:
* Snellere feedback op code wijzingen en problemen worden vroeger gedetecteerd
* Doordat alles minder handmatig gecontroleerd moet worden verloopt het ontwikkelen van projecten veel vlotter
* Door het gebruiken van autmatische tests ga je de kans op menselijke fouten verkleinen waardoor het eind resultaat van hogere kwaliteit is.


# 2. Het opzetten van een CI / CD Pipeline
## 2.1 Voorbereiding
We gebruiken voor dit stappenplan de tutorial van Docker “getting-started”, dit is een vrij simpele todo lijst beheerder die draait op [Node.js](http://node.js/)

we clonen de getting started repository met:
```git clone https://github.com/docker/getting-started-app.git```
```cd getting-started-app```

Hier na krijgen we de deze bestanden in de getting-started map.

<img width="607" height="267" alt="afbeelding" src="https://github.com/user-attachments/assets/2d8b892c-a5f8-4e8b-b4cd-61d2e52876d7" />
## 2.2 Dockerfile maken

De applicatie die we hebben gekozen heeft al zelf een docker file, we zullen deze dan ook gebruiken. Hier onder een korte uitleg:

``` dockerfile
FROM node:lts-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

> FROM node:lts-alpine: Gebruikt een lichtgewicht Linux image met Node.js en Yarn

> WORKDIR /app: Stelt de werkdirectory in de container in

> COPY . .: Kopieert alle broncode naar de container

> RUN yarn install --production: Installeert alleen de productie dependencies

> CMD ["node", "src/index.js"]: Definieert het commando om de app te starten

> EXPOSE 3000: Documenteert dat de app draait op poort 3000

Goed wanneer dat in orde is kunnen we de image builden met:
`docker build -t getting-started .`

Hierna gaan we de container eens starten om te kijken als alles juist is verlopen
`docker run -d -p 127.0.0.1:3000:3000 getting-started`

we gaan naar localhost:3000 en als we dit scherm zien weten we dat we goed bezig zijn.

<img width="364" height="136" alt="Screenshot 2025-08-17 201651" src="https://github.com/user-attachments/assets/bbe8d8cc-0971-48c3-9751-aa65b41804cf" />

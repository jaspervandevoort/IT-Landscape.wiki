# 1. CI/CD Pipeline
## 1.1 Wat is CI/CD?

Continuous Integration en Continuous Deployment (CI/CD) zijn manieren van van softwareontwikkeling die vandaag de dag veel gebruikt worden. bij Continuous Integration wordt gewijzigde code automatisch getest en gebuild in een gedeelde repository. 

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

``` yml
FROM node:lts-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```



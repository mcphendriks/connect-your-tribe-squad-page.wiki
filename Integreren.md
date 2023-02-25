# Integratiefase publiceren
- In de integratiefase heb ik de serveromgeving "cyclic" als hostingpartij gebruikt om de pagina te publiceren. 

<img width="500" alt="Screenshot 2023-02-17 at 09 34 56" src="https://user-images.githubusercontent.com/106346778/219594321-d5a9e5b3-e9c9-4285-a3fa-4da61be601c2.png">

## Installatie Node.js
1. installeer de Node ontwikkelomgeving, kies 18.14.0 LTS

2. Voer in de terminal het commando npm install uit (Je gebruikt NPM, om een express inclusief alle afhankelijkheden te installeren.

3. Voer in de terminal het commando npm start uit. er verschijnt over het opstarten van de server: Application started on http://localhost:8000/.

## Mappen inrichten in Node.js

1. Mappen inrichten onder /public, /public/style voor je stylesheets en /public/assets voor je afbeeldingen. (de /public/ map is bij het opstarten van jouw Node/Express omgeving bereikbaar op http://localhost:8000) Als je vanuit jouw HTML verwijst dan doe je dat dus naar /style/style.css als je CSS bestand in het mapje /public/style/style.css staat.
2. Split de HTML-code in drie delen: De hele sectie, inclusief de openen tag komen in /views/partials/head.ejs te staan. De en tags komen in /views/partials/foot.ejs te staan. Deze delen zetten we apart neer omdat ze op elke pagina in een site hetzelfde zijn. Met EJS JavaScript kunnen we deze delen samenvoegen en hoeven we onszelf minder te herhalen.. DRY FTW!
3. Zet de rest van de HTML in /views/index.ejs. 
4. De opdracht die je hier ziet is de EJS manier om bestanden te includen: <%- include('./partials/head') %> zegt zoveel als, neem de inhoud van het head.ejs bestand en plaats dat hier.






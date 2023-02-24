# Bouwfase Squad-page

In de bouwfase werk ik mijn ontwerp uit met Node en JSON en haal ik gegeven op uit de [WHOIS API](https://whois.fdnd.nl/).

## index.ejs code

Deze code is geschreven in EJS met behulp van een Javascript loop en haalt gegevens op uit de (REST API)
- EJS is een JavaScript-templating 
- Zorgt voor het om HTML-templates eenvoudige te make te hergebruiken met behulp van JavaScript.
- Wordt gebruikt voor het maken van dynamische HTML-pagina's 
- Haalt gegevens op die zijn opgeslagen in een server-side database (Node.js) Tip: Je kan ook client-side werken met EJS. 
- Je kunt variabelen, loops, conditionals en andere JavaScript-functies gebruiken

kortop, EJS is een JavaScript-template die wordt gebruikt voor het maken van dynamische HTML-pagina's op de server-side. EJS zorgt ervoor dat je HTML eenvoudig kan hergebruiken door sjablonen, zoals header en footer. Het wordt vaak gebouwd in combinatie met Node.js

```
 <section>
        <!-- members in een foreach loop -->
        <% squad.members.forEach(member=> { %>
          <!-- Als de member een avatar heeft toegevoegd in de API, wordt deze getoond (true) -->
          <% if (member.avatar) { %>
            <div class="section-content">
              <img class="img-cloud" src="/assets/cloud.png" alt="background-cloud" />
              <img class="img-avatar" src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
              <!-- Als de member geen avatar heeft toegevoegd in de API (false), wordt het else-statement uitgevoerd -->
              <% }else{ %>
                <img class="img-placeholder" src="/assets/placeholder.png" alt="Placeholder avatar" />
                <% } %>
                  <h2>
                    <%= member.name %>
                  </h2>
            </div>
      </section>
```

## Javascript met behulp van een Node.js-omgeving en de Express.js-bieb.
- Het eerste deel haalt gegevens uit API met behulp van fetch() en parsed deze als JSON.
- Het tweede deel voegt tijdelijke dummy data toe aan data als er geen ambitie is opgegeven in de API. Dit wordt gedaan door een willekeurige ambitie te selecteren uit een array(ambities uit in de parameter) deze toe te voegen aan elk lid van de "squad" in data.
- Het derde deel stelt een route in voor de indexpagina van de website, waarbij data wordt gefilterd op basis van de ambitie die is opgegeven in de queryparameter. 

kortom, Het doel van de code is om een API op te halen van een externe URL, dummy data toe te voegen als er geen ambitie is opgegeven in de API-gegevens en deze vervolgens te filteren op basis van een queryparameter(Frontend engineer', 'HTML/CSS developer', 'Frontend webdesigner', 'Not yet defined) en deze te tonen in een sjabloon: index.ejs.

### index.js code
``` 
// De URL wordt gebruikt om informatie op te halen van de API
const url ='https://whois.fdnd.nl/api/v1/squad/squat-c-2022' 
// Fetch gegevens op van de opgegeven URL, parsed deze als JSON en wijst het resultaat toe aan de variabele "data".
const data = await fetch(url).then((response) => response.json())
```

```
// Tijdelijke Dummy data
const ambitions = ['Frontend engineer', 'HTML/CSS developer', 'Frontend webdesigner', 'Not yet defined'];
data.squad.members.forEach(function(member) {
  if (!member.ambition) {
    // Pak een random ambition en zet deze in de member
    member.ambition = ambitions[Math.floor(Math.random() * ambitions.length)]
  }
})
```

```
///Maak de route in de index voor het filteren van de dummy data links 
app.get('/', function (req, res) {
  ///filteren dummy (data)
  const filtered = structuredClone(data)

  if (req.query.ambition) {
    filtered.squad.members = filtered.squad.members.filter((member) => member.ambition == req.query.ambition)
  }
  res.render('index', filtered)
})
```


***

## Conflicten
_Tijdens het bouwen van de code ben ik  onderstaande conflicten tegen gekomen._
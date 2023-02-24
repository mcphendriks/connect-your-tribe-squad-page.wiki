In de bouwfase werk ik mijn ontwerp uit met Node en JSON.


- Fork deze leertaak en clone deze op jouw computer.
- Open deze leertaak in jouw editor (bijv. Visual Studio Code).
- Open de terminalen voer het commando npm install. Je gebruikt NPM om een express inclusief alle afhankelijkheden te installeren.
- Kopieer de files van je visitekaartje opdracht naar deze leertaak om met Node en JSON aan de slag te kunnen. (index.js, /views en /public
...

Deze code is geschreven in EJS met behulp van een Javascript loop.
-EJS is een JavaScript-templating 
-Zorgt voor het om HTML-templates eenvoudige te make te hergebruiken met behulp van JavaScript.
-Wordt gebruikt voor het maken van dynamische HTML-pagina's 
-Haalt gegevens op die zijn opgeslagen in een server-side database (Node.js) Tip: Je kan ook client-side werken met EJS. 
-Je kunt variabelen, loops, conditionals en andere JavaScript-functies gebruiken

kortop, EJS is een JavaScript-template die wordt gebruikt voor het maken van dynamische HTML-pagina's op de server-side. EJS zorgt ervoor dat je html eenvoudig kan hergebruiken door sjablonen, zoals header en footer. Het wordt vaak gebouwd in combinatie met Node.js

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
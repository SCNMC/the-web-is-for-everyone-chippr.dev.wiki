# Bouwen
Ik ben begonnen door alle pakketten die ik nodig heb te installeren (Node fetch, ejs en Express). Vervolgens ben ik mapjes gaan maken die ik nodig heb voor dit project. Ik heb het mapje "Views" gemaakt met daarin een map met de naam "partials". In de map partials komen mijn .ejs bestanden te staan **(foot.ejs, head.ejs, index.ejs, detail.ejs)**. Foot.ejs en head.ejs heb ik daarna toegevoegd aan de index.ejs door **<%- include('./partials/head') %> en <%- include('./partials/foot') %>** aan het begin en einde van de index.ejs neer te zetten. Hierdoor komen de header en de footer te staan zonder dat je de hele code hierin hoeft te zetten.

Voor alles css bestanden en afbeeldingen heb ik een mapje gemaakt met de naam **"public"**. Deze roep ik aan in "main.js" door gebruik te maken van deze code <img width="247" alt="Schermafbeelding 2022-04-07 om 15 49 24" src="https://user-images.githubusercontent.com/90189750/162214579-850c2e2b-f921-4ea7-a731-c584ceaadf42.png">. Nadat ik dit gedaan had ben ik de data gaan fetchen uit de api. Ik ben begonnen met de overzichtpagina dit heb ik gedaan door deze code te schrijven:



<img width="635" alt="Schermafbeelding 2022-04-07 om 15 38 53" src="https://user-images.githubusercontent.com/90189750/162212168-2de14359-dab9-4016-b03e-725bdb128534.png">

Hiermee haal ik de projecten van chippr uit de API en render ik dit naar "index". 

<img width="491" alt="Schermafbeelding 2022-04-07 om 15 41 04" src="https://user-images.githubusercontent.com/90189750/162212641-a034c5f5-8409-4fc3-84cb-92b89160df71.png">

Daarna heb ik de de data die ik wil laten zien 
<% tussen deze tekens gezet zoals op de afbeelding te zien%>. 

Ditzelfde heb ik gedaan voor de detail page:

<img width="569" alt="Schermafbeelding 2022-04-07 om 15 48 17" src="https://user-images.githubusercontent.com/90189750/162214312-473ce495-8304-4ad1-851b-c5269176292b.png">

Titel en shirt description van de projecten:

<img width="332" alt="Schermafbeelding 2022-04-07 om 15 51 42" src="https://user-images.githubusercontent.com/90189750/162215010-edca6afc-d242-41c4-b4cc-5e5fcf4f36c3.png">

General informatie van de projecten:

<img width="349" alt="Schermafbeelding 2022-04-07 om 15 54 27" src="https://user-images.githubusercontent.com/90189750/162215600-3e11120c-0829-475e-9af8-9cf30517e4a4.png">

Om vervolgens te testen of alles het doet moet je dit lokaal gaan hosten. Door deze code te schrijven en in de terminal node . of node main.js ligt eraan hoe jouw .js bestand heet te schrijven word deze port beschikbaar en kan je dit gaan hosten

<img width="704" alt="Schermafbeelding 2022-04-07 om 15 55 52" src="https://user-images.githubusercontent.com/90189750/162215938-ab2b2358-13c0-4222-8245-455a293082d3.png">


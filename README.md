# Fred AI Studio

## GitHub Pages (chat, code, testvenster)
Maak een nieuwe openbare repository, upload de uitgepakte bestanden direct in de hoofdmap. Ga naar Settings > Pages > Deploy from a branch > main > / (root) > Save. Open de getoonde website. Klik op Verbinden met Puter en zo nodig nogmaals om in te loggen. Puter is een externe dienst met mogelijke limieten. Webonderzoek hangt af van het model. De chat loopt niet door als je het tabblad sluit. Chatgeschiedenis blijft alleen tijdens de sessie beschikbaar.

## Optioneel: Render (achtergrondtaken)
Maak een aparte Node Web Service op Render gekoppeld aan deze repository. Build command: npm install. Start command: npm start. Stel OPENAI_API_KEY (met API-tegoed) en FRED_AI_PASSWORD (minimaal 20 willekeurige tekens) in bij Environment. Zet deze nooit op GitHub. Open de Render-URL in plaats van de GitHub Pages-URL. De knop Achtergrondtaken verschijnt wanneer de server is ingesteld. De server voert 3 of 6 AI-stappen uit, met webonderzoek, zolang de server actief blijft. Taken kunnen geld kosten en stoppen bij slaapstand of herstart. Optioneel FRED_AI_DATA_DIR naar een permanente privémap buiten de projectmap. Zonder permanente opslag kunnen taken verdwijnen. De AI levert code, voert die niet zelf uit. Het testvenster blokkeert externe bestanden en netwerkverkeer.

## GitHub-koppeling
Vul eigenaar/multigames in (openbare repo). Klik Nieuwste commit ophalen. Bij elke AI-vraag wordt de laatste commit gecontroleerd; elke vijf minuten ook zolang de pagina zichtbaar is. Maximaal zes relevante codebestanden of fragmenten worden naar Puter gestuurd (65.000 tekens code). Geen volledige repository-analyse, geen automatische commits. Verbeterideeën voorbereiden vult de prompt; klik Versturen. Privérepos worden niet ondersteund. GitHub API heeft limieten. Achtergrondtaken zijn ongewijzigd en gebruiken deze koppeling niet.

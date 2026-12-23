# Hoe de systemen van Impact Connect werken

Dit document beschrijft stap voor stap wat er gebeurt bij elk van de drie diensten voor studenten. Het is bedoeld om in één keer door te lezen: wat doet de student, wat gaat vanzelf, en wat moeten wij zelf doen.

**Laatst bijgewerkt:** 23 december 2026

**Houd dit bij.** Verandert er iets aan de werking, dan hoort die wijziging hier meteen in. Dat staat ook als afspraak in CLAUDE.md, in de repo van de website en in die van de WhatsApp-bot, zodat iedereen die met Claude Code aan een van beide werkt dit document bijwerkt in dezelfde beurt als de wijziging zelf.

---

## Dienst 1 — een gesprek voeren

Een student boekt zelf een gesprek, wij spreken hem, en daarna loopt de hele nazorg automatisch: hij krijgt onze aanbevelingen, geeft een cijfer, en een maand later vertelt hij wat ervan gekomen is.

### Wat de student doet

1. Klikt op **Plan an appointment** en doorloopt vier stappen: je interesses, wat praktisch past (betaald of niet, taal), een moment kiezen, en je gegevens.
2. Kiest een tijdslot uit het vaste rooster: **dinsdag 10 tot 17 uur (Noah), woensdag 13 tot 17 uur (een van ons twee), vrijdag 10 tot 17 uur (Zoya)**. Hij ziet zes weken vooruit, kan niet binnen 48 uur boeken, en er passen maximaal drie gesprekken op één dag. Een slot is een heel uur en het laatste begint om 16:00; het gesprek duurt 45 minuten, in **The Playground in Building VMC**.
3. Past er niets, dan kiest hij "None of these times work for me". Dan nemen wij zelf contact op om een moment te zoeken.

### Wat er automatisch gebeurt

4. De afspraak komt in de Google Agenda **Gesprekken** van contact@impactconnectutrecht.com, gedeeld met Zoya en Noah. De student krijgt een agenda-uitnodiging en een bevestigingsmail.
5. Er komt een regel in de sheet *LINKED TO BOT*, tabblad **aanvragen voor gesprekken**, met alles uit het formulier, een kenmerk, de datum en wie het gesprek doet.
6. **Een half uur na afloop** van het gesprek krijgt contact@ de mail *"What did you recommend to …?"*, met een link naar onze eigen invulpagina.

### Wat wij zelf doen: één handeling

7. Open die link en vink aan welke programma's je hebt genoemd, typ eventueel een losse tip, en vink de alumni aan die passen. De pagina stelt er vijf voor; de hele lijst staat eronder. Klik op **Opslaan**.

### Wat daarna weer automatisch gaat

8. De student krijgt meteen zijn mail: de aangeraden programma's met klikbare namen, de alumni zonder naam (alleen studie en huidige rol, met een knop om een introductie aan te vragen), de losse tip als zin, en vijf knoppen om het gesprek een cijfer te geven. Is het na 20:00 uur, dan gaat de mail de volgende ochtend om 09:00 uur.
9. Vergeten wij het formulier? Na **vier dagen** komt er één herinnering bij contact@. De student krijgt zijn mail pas als wij het formulier hebben opgeslagen. Slaan we het nooit op, dan krijgt hij ook geen cijfervraag en geen mail na dertig dagen.
10. Klikt hij op een cijfer, dan staat dat meteen vast. Op de pagina die opent kiest hij wat hij ermee gaat doen, kan hij in eigen woorden iets typen, en kan hij een recensie achterlaten voor op de website.
11. Geeft hij een **1 of een 2**, dan krijgt contact@ diezelfde dag een seintje, zodat we er nog iets mee kunnen.
12. **Dertig dagen** na het gesprek volgt één laatste mail: *"Did anything come of it?"* met vier knoppen en daarachter een tekstvak.

### Waar alles terechtkomt

13. Alles landt op dezelfde regel in *aanvragen voor gesprekken*: Teammail op, Aangeraden programma's, Extra tip, Voorgestelde alumni, Vastgelegd op, Nagevraagd op, Cijfer, Vervolg, Toelichting, Maandmail op, Uitkomst en Uitkomst toelichting.
14. Recensies komen in het tabblad **Recensies**. Ze verschijnen pas op de website nadat iemand van ons in de kolom "Op de site" yes zet.
15. Bovenaan de homepage staat een kort citaat. Dat staat er meteen, nog voordat de sheet is opgehaald, en komt dan uit `data.js`. Daarna vervangt de sheet het. **Zet je de bovenste recensie in de sheet ooit op "no", haal hem dan ook uit `data.js`**, anders is hij bij het laden nog even te zien.

### Uitzonderingen die vanzelf goed gaan

16. Haal je de afspraak uit de agenda, dan stopt de hele keten.
17. Verzet je de afspraak, dan telt alles vanaf de nieuwe datum.
18. **Een dag of een week dichtzetten doe je in de agenda "Gesprekken".** Alles wat daarin staat blokkeert de uren die het raakt, ook een afspraak van een hele dag of van meerdere dagen. Zet je er één afspraak van 21 december tot en met 2 januari in, dan is die hele periode weg bij de student. Let op: in de gewone agenda van contact@ werkt dat niet. Daar blokkeren alleen afspraken korter dan vier uur, zodat een werksessie van negen tot vijf niet per ongeluk het hele spreekuur wegneemt. Het script kent geen feestdagen en vakanties; die zet je dus zelf dicht.
19. Elke mail heeft onderaan een link waarmee de student verdere post over dat gesprek stopt. Tussen 20:00 en 09:00 uur versturen we studenten niets.

### Waar het in de code staat

- Het rooster, de 48 uur, de zes weken en het maximum per dag: formulier-backend/Gesprekken.gs
- De hele nazorg, de mails en de pagina's erachter: formulier-backend/Opvolging.gs
- Het boekingsformulier op de site: script.js

---

## Dienst 2 — evenementen bezoeken

### Wat de student doet

1. Opent **Events** op de site en ziet alles wat eraan komt, met het aantal erbij. Hij kan filteren op thema: energie, bestuur, ecologie en voedsel, steden, business en innovatie, en algemeen. Het event van een partner staat groot bovenaan de pagina en vooraan bij **Coming up** op de homepage, met het label Partner event. Nu is dat het Sustainability Career Event van SustainableMotion.
2. Klikt op een event en komt op de aanmeldpagina van de organisator. Wij regelen de inschrijving niet; wij brengen het onder de aandacht.
3. Wordt lid van de **WhatsApp-community** via de knop op die pagina of de QR-code: één algemene groep en vijf themagroepen. Gratis, en je kunt er altijd weer uit.
4. Mist hij iets, dan stuurt hij het ons via **Tip ons een event**; dat opent een mail naar contact@.

### Waar de events vandaan komen

5. Uit één Google Sheet: **LINKED TO BOT Events Database**. De site leest dat tabblad bij elk bezoek opnieuw, dus wie er iets in zet hoeft niets te pushen en niemand hoeft iets te publiceren. Sinds 4 november 2026 is dat de versie van contact@. Er staat een oudere sheet met dezelfde naam bij Pim; die wordt niet meer gelezen, dus werk daar niet meer in.
6. De kolommen die meetellen: Event, Short description, Date, Time, Location, Cost, Registration link en Category.
7. Zet je **Good to send?** op `No`, dan verdwijnt het event van de site én gaat de bot er niets mee doen. **Leeg laten telt als ja.**
8. Staan er twee thema's in één cel ("Energy, Governance"), dan pakt de site het eerste. Een onbekend thema belandt onder Algemeen.
9. Een event waarvan de datum voorbij is, valt vanzelf van de site. Alleen een maand invullen mag ook ("November 2026"), maar dan kan de bot er geen herinnering voor rekenen.
10. Naast Events heeft de sheet een tabblad per thema: General, Business & Innovation, Ecology & Food, Energy, Governance en Cities. Daarin staan dezelfde events, op datum gesorteerd. Een event met twee thema's staat in beide tabbladen.
11. Die thematabbladen blijven vanzelf gelijk met Events. Pas je iets aan in Events, dan verandert het in het thematabblad mee. Pas je iets aan in een thematabblad, dan gaat het naar Events en naar het andere thematabblad waar het event eventueel ook staat. Verander je de categorie, dan verhuist het event. Een nieuw event mag je in Events of in een thematabblad typen.
12. Elk uur, en via het menu **Impact Connect → Alles gelijktrekken**, worden de thematabbladen opnieuw opgebouwd uit Events. Bij twijfel wint Events. Verwijderen doe je daarom in Events: een rij die je alleen uit een thematabblad haalt, komt terug. Wat de bot, Claude of een andere koppeling in de sheet verandert, komt pas bij dat rondje van elk uur in de thematabbladen, dus zet zulke wijzigingen altijd in Events. Elke rij in Events en de thematabbladen krijgt vanzelf dezelfde opmaak: afwisselend lichtgroen en wit, randen, de naam vet. Plak je iets met een eigen opmaak, dan zet het script die meteen terug.

### Wat de bot doet (Impact Radar, draait op Railway)

13. Leest dezelfde sheet en stuurt per event **ongeveer drie weken van tevoren** een herinnering naar de themagroep die bij de categorie hoort, of naar de algemene groep als het thema onbekend is.
14. Verstuurt alleen op **dinsdag, woensdag en donderdag om 12:50**, Nederlandse tijd. Dat is het lunchmoment, want dan wordt er gelezen.
15. Reageert iemand met een **duim** op zo'n herinnering, dan krijgt die een privébericht met een agenda-uitnodiging: een Google Agenda-link en een los bestand voor Apple en de rest. De bot onthoudt 120 dagen wie dat al kreeg, zodat niemand het dubbel krijgt, en stuurt er maximaal 150 per dag.
16. Het **maandoverzicht staat uit sinds 14 oktober 2026**, omdat het team de maand zelf aankondigt met een poster. Weer aanzetten kan in Railway, met de schakelaar SEND_OVERVIEW.
17. De bot hangt aan een WhatsApp-account op een eigen simkaart. Raakt die verbinding los, dan moet hij opnieuw gekoppeld worden met een QR-code.

### Wat wij zelf doen

18. Events in de sheet zetten en bijhouden: naam, datum, tijd, plek, kosten, aanmeldlink en categorie. Iets niet rondsturen? `No` in Good to send?. Dat mag in Events of in een thematabblad; verwijderen alleen in Events. Een event van een partner uitlichten gaat niet via de sheet: die partner moet met de naam van het event in EXTRA_PARTNERS in data.js staan, en daarvoor is een push nodig.
19. De poster maken voor de maandaankondiging.
20. Verandert er iets aan de code van de bot, dan is pushen niet genoeg: in **Railway** moet er nog op Deploy geklikt worden.

### Waar het in de code staat

- De site: EVENT_SHEET en EVENT_COLS in data.js en script.js, de pagina zelf is events.html
- Partnerevents: EXTRA_PARTNERS in data.js, uitgelicht door paintUitgelicht() in script.js
- De bot: de map whatsapp-bot, met de instellingen in src/config.js en het rooster in src/scheduler.js
- De thematabbladen gelijk houden: events-sheet/Gelijktrekken.gs, geplakt in de sheet onder Extensies → Apps Script. Aanzetten met syncInstalleren, uitzetten met syncUitzetten.

---

## Dienst 3 — een alumnus benaderen

### Wat de student doet

1. Opent **Ask an alumni**. Daar staan twee routes: weet hij al wie hij zoekt, dan de lijst; weet hij dat niet, dan eerst een gesprek met ons.
2. Bekijkt de lijst. Hij ziet **geen namen**: alleen opleiding (bachelor en master), huidige rol, eerdere rol, de thema's, en of die persoon deze periode nog ruimte heeft. Wie vol zit staat er wel bij, maar is niet aan te vragen.
3. Kiest iemand en vult het formulier in: zijn vraag (hij moet er echt iets over schrijven), zijn vakgebied, wat voor organisatie hij zoekt, eventueel een specifieke rol of plek, wat hij eruit wil halen, plus naam, mailadres en studie.
4. Past er niemand, dan vult hij het formulier **"Nobody on the list fits your question?"** in. Dat komt in het tabblad *Alumni die we nog missen*, onze wervingslijst.
5. Per student mogen er **twee aanvragen tegelijk** openstaan. Daarna moet hij er eerst een afwachten.

### Wat er automatisch gebeurt

6. Het script zoekt **drie kandidaten**: de gevraagde alumnus plus twee die qua thema's aansluiten en nog ruimte hebben.
7. contact@ krijgt één mail met die drie, met per persoon waarom hij past en hoeveel ruimte hij nog heeft, en een knop per persoon. Er is ook een knop voor "niemand". Die knoppen werken **zeven dagen**.
8. De aanvraag komt in het tabblad **Alumni introducties** te staan, met status "wacht".
9. De student krijgt meteen een bevestiging dat we ernaar kijken.

### Wat wij zelf doen: één klik

10. Klik in die mail op de persoon die je kiest. Meer niet.

### Wat daarna weer vanzelf gaat

11. De **alumnus** krijgt de vraag van de student per mail, met de student in de cc. Zo hebben ze elkaars adres en kan het gesprek beginnen. De toon van die mail volgt zijn eigen voorkeur: schrijven, bellen of videobellen.
12. De **student** krijgt bericht dat hij is voorgesteld, aan wie, en wat er van hem wordt verwacht: snel reageren, de vraag concreet houden, en ons laten weten hoe het ging. Kozen wij iemand anders dan hij vroeg, dan staat erbij waarom, met de vraag of hij liever wacht op zijn eerste keuze.
13. Kies je **"niemand"**, dan krijgt de student een nette afwijzing met twee alternatieven uit de lijst, zodat zijn zoektocht niet stopt.
14. De teller van die alumnus loopt meteen op. Zit hij daarmee vol voor deze periode, dan verdwijnt hij vanzelf uit de aanvraagbare lijst.
15. **Drie weken later** krijgt de student één mail met de vraag hoe nuttig het was: één klik voor een cijfer, en daarna ruimte voor een toelichting. Dat belandt bij dezelfde regel in *Alumni introducties*.

### Hoe iemand op de lijst komt

16. Een alumnus vult zelf het aanmeldformulier in. Dat komt in de sheet **LINKED TO WEBSITE alumni database**. Het script leest daaruit en schrijft er nooit in.
17. Hij staat pas op de site als de **toestemmingskolom "yes"** zegt, en hij bepaalt zelf hoe vaak hij benaderd mag worden en op welke manier.
18. De site ververst de lijst elke vijf minuten. Wil je een nieuwe aanmelding meteen zien, draai dan wisAlumniCache in de Apps Script-editor.
19. In de lijst staat één testprofiel. Studenten zien dat niet; het verschijnt alleen op alumni.html?test=1. Gebruik dat profiel als je de keten wilt uitproberen, nooit een echte alumnus.

### Alumniverhalen: hoe ziet het werk er echt uit?

20. Alumni krijgen één keer een persoonlijke mail met wat we al van ze weten (huidige baan, eerdere rol, studie) en een knop naar hun eigen formulier. Daar beantwoorden ze zoveel van de zes vragen als ze willen: een gemiddelde werkdag, hoe ze er kwamen, skills, wat je leuk moet vinden, voor wie het niet past, en tips. Ze kunnen ook hun gegevens verbeteren.
21. Onderaan zetten ze zelf een vinkje als het op de site mag, zonder naam en zonder werkgever. Dat vinkje staat standaard uit. Dezelfde link later opnieuw gebruiken werkt de antwoorden bij.
22. De antwoorden komen in het tabblad **Alumni verhalen** van de bot-sheet, en contact@ krijgt bij elk verhaal een seintje.
23. Op de pagina **Paths** (paths.html) komt een verhaal pas als drie dingen kloppen: de alumnus zette het vinkje, jullie zetten **Op de site** op yes, en bij **Op de site als** staat een omschrijving van de rol zonder werkgever. Die vult het script zelf in als een verhaal binnenkomt: de huidige baan, met alles na "at", "bij", "for" of "@" eraf ("Research scientist at TNO" wordt "Research scientist"). Staat er alleen een bedrijfsnaam, dan blijft de cel leeg en typ je hem zelf. Lees hem altijd na voordat je yes zet: we beloven de alumni dat hun werkgever niet op de site komt. Ook **Richting** vult het script zelf in, met dezelfde thema's als op de alumnipagina; dat worden de filterknoppen. Wat jullie zelf in die twee kolommen typen blijft staan. Voor verhalen van voor 26 november 2026 vult vulVerhaalKolommen ze alsnog in. Naam, mailadres en de baan zoals de alumnus die zelf schreef komen nooit op de site.
24. De site ververst de verhalen elke vijf minuten; wisVerhaalCache doet het meteen.
25. Versturen doe je in de Apps Script-editor, in Verhalen.gs: eerst testVerhaalMail (alleen naar het testprofiel), dan toonVerhaalWachtrij (wie hem krijgt, zonder te versturen), en pas daarna stuurVerhaalMails (meteen) of planVerhaalMailsMorgen (de volgende ochtend om 09:30, één keer; contact@ krijgt daarna een mail met hoeveel er verstuurd zijn, en annuleerVerhaalMails zet de planning weer uit). Allebei werken alleen als VERHAAL_MAILS_AAN bovenin Verhalen.gs op true staat; dat is sinds 25 november 2026 zo. Niemand krijgt de mail twee keer.
26. Paths staat nog niet in het menu. Dat komt als er genoeg verhalen goedgekeurd zijn.

### Waar het in de code staat

- Alles van het loket zit in formulier-backend/Loket.gs: de lijst die de site krijgt, het kiezen van de drie kandidaten, de mails, de knoppen en de navraag na drie weken.
- De alumniverhalen: formulier-backend/Verhalen.gs (de mail, het opslaan en wat de site mag zien), verhaal.html en paths.html, met de vragen zelf in ALUMNI_VRAGEN in script.js.

---

## Programma's aan de site toevoegen

Nieuwe programma's komen eerst als voorstel in het tabblad Exa inbox van de sheet LINKED TO WEBSITE Programmes Database. Wij kiezen welke erop mogen, en een dagelijkse taak van Claude zoekt de rest uit en zet ze op de site.

### Wat wij zelf doen

1. Kijk bij een voorstel of **Suggested tab** klopt. Dat bepaalt in welke categorie het programma komt; pas het zo nodig eerst aan.
2. Zet **Keep?** op yes of no. Het maakt niet uit wie dat doet, zolang diegene de sheet mag bewerken. Yes is meteen de goedkeuring: er komt geen tweede controle voordat het programma op de site staat.
3. Kijk af en toe in de kolom **Status**. Staat er "Even nakijken", dan is het programma niet geplaatst en staat de reden erbij. Los het op en maak de cel Status leeg, dan probeert de taak het de volgende ochtend opnieuw.

### Wat er automatisch gebeurt

1. **Elke ochtend rond 07:00 uur** pakt de taak alle regels met yes en een lege Status. Er is geen maximum per dag.
2. Hij leest de website van het programma en vult omschrijving, aanmelddatum, duur, taal, niveau, locatie, kosten en thema in. Wat niet op de website staat blijft leeg, en dat staat dan in Status.
3. Het programma komt onderaan het tabblad van zijn categorie en staat daarmee meteen op de site. Alleen de categorie Programs from other university staat op de site nog uit.
4. In de sheet Programmes Catalogue for Matching Platform komt een regel met labels, zodat de studentengids het programma ook kent. Die haalt elk uur de nieuwste versie op. Het vinkje bij **Who can join checked** zetten wij zelf, na controle.
5. In Status komt de datum en de plek te staan. Een programma dat al in de database staat, gestopt is of waarvan de website niet te lezen is, plaatst hij niet.

### Goed om te weten

1. Een yes later weghalen haalt het programma niet van de site. Verwijder dan de regel in het tabblad van de categorie en de regel in de Catalogue.
2. Laat de kolomkoppen in de Exa inbox en de Catalogue staan zoals ze zijn. Verandert er een, dan stopt de taak.
3. De taak heet "Impact Connect: Exa inbox naar programmadatabase" en draait in de cloud, op het Claude-account van degene die hem heeft ingesteld. Diegene kan hem op claude.ai/code/routines ook meteen laten lopen, of uitzetten. Vervalt dat account of de koppeling met Google Sheets, dan stopt de taak.

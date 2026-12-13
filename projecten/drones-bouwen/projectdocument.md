# Drone bouwen — concept lessenreeks

**HAVO-P Profielproject · havo 4 · met Summa Mechatronica**

> **Status:** concept, versie 2 (28 september 2026). Teruggezet uit `lessenreeks-concept.pdf`; de oorspronkelijke HTML-bron is verloren gegaan. Dit bestand is vanaf nu de bron. Leerlingteksten per les staan in `lessen/` en op de leerlingpagina `drone-bouwen.html`; die groeit per week.
> Punten tussen [rechte haken] staan nog open — zie hoofdstuk 8.

| Lesdag | Periode | Bijeenkomsten | Groepen | Eindproduct |
|---|---|---|---|---|
| dinsdag 13:00–16:00 | 1 dec 2026 – 23 feb 2027 | 10 | duo's, elk 4 motoren | werkende drone |

---

## 1. Kader

Havo 4-leerlingen bouwen in duo's een drone bij Summa Mechatronica. Elk duo krijgt een eigen set van vier motoren en ontwerpt daar zelf het frame bij. De theorie wordt per les gegeven door een vakdocent van Summa met eigen expertise.

### Wat de leerlingen maken

| Nr | Onderdeel | Techniek | Wie doet wat |
|---|---|---|---|
| 1 | Frame | Onshape → lasersnijden aluminium | Leerlingen tekenen op basis van de eigen motoren; Summa lasert |
| 2 | Busjes | Draaibank | Leerlingen draaien zelf |
| 3 | Onderstel | Onshape → 3D-printen | Leerlingen ontwerpen zelf; houdt de motoren vrij van hoog gras |
| 4 | Elektronica | Solderen en monteren | Leerlingen solderen en monteren alle onderdelen — zie [onderdelen.md](onderdelen.md) |
| — | Oefenprintplaat | Solderen | Soldeeroefening op 1 december (les 1), individueel; staat los van de drone |

### Twee droneklassen

De onderdelen zijn besteld (zie [onderdelen.md](onderdelen.md)): 10 drones, één per duo, in twee klassen.

| Klasse | Stack | Motoren | Aantal |
|---|---|---|---|
| Klein (5-inch-klasse) | GEPRC Taker F405 BLS 50A | EMAX ECO III 2306 2400KV | 5 |
| Groot (7-inch-klasse) | T-Hobby Velox F7 SE + V70A SE | EMAX ECO III 2807 1500KV | 5 |

Elke drone: XR1 ELRS-ontvanger, DOGCOM 4S 1300mAh-accu. Gedeeld: 2 RadioMaster Zorro-zenders, 1 HOTA D6-lader. De klasse bepaalt motorafstand, boorpatroon en propellerruimte van het frame.

### Vaste lesopbouw op Summa

| Tijd | Onderdeel |
|---|---|
| 13:00–13:30 | Theorie door een vakdocent van Summa |
| 13:30–15:40 | Practicum |
| 15:40–16:00 | Opruimen, logboek bijwerken, deelvraag van de week |

---

## 2. Deelvragen (5W1H)

Zes vragen als rode draad: geïntroduceerd in les 1, doorlopend beantwoord met bewijs in het logboek, samengevat in de presentatie.

| # | Deelvraag | Lessen |
|---|---|---|
| 1 | **Wie** werken er in mechatronicabedrijven aan technologie zoals drones, en wat doen zij precies? | 1–2 |
| 2 | **Wat** bepalen de motoren van een drone voor het ontwerp van het frame? | 3–4 |
| 3 | **Waar** moeten de motoren en de andere onderdelen op een drone zitten, en waarom daar? | 4–6 |
| 4 | **Wanneer** is een drone veilig om aan te sluiten, te testen en te vliegen? | 7–9 |
| 5 | **Waarom** kiezen ontwerpers voor een drone verschillende materialen, zoals aluminium voor het frame en PLA voor het onderstel? | 5–6 |
| 6 | **Hoe** werken motor, ESC, flight controller en accu samen zodat een drone vliegt? | 7–8 |

---

## 3. Leerdoelen

De leerling kan:

1. onderbouwen welk werk of welke opleiding in de mechatronica wel of niet bij hem of haar past, met voorbeelden van wat mensen doen bij de bezochte opleidingen en bedrijven (zoals Summa en Frencken);
2. uit de gegevens van de eigen motoren en onderdelen een eisenlijst voor het frame opstellen, en bij elke eis uitleggen waar die vandaan komt;
3. in Onshape een eigen frame en onderstel ontwerpen die aan de eisenlijst voldoen en maatvast genoeg zijn om te lasersnijden en te 3D-printen;
4. busjes draaien op de draaibank en met een schuifmaat aantonen dat ze binnen de tolerantie vallen;
5. de elektronica van de drone solderen en alle onderdelen op het frame monteren volgens de vaste werkwijze;
6. met een multimeter spanning en doorverbinding meten, en zo een fout vinden voordat er spanning op de schakeling komt;
7. de drone in de goede volgorde veilig aansluiten, testen en vliegen, en bij elke stap uitleggen welk risico die stap voorkomt;
8. met een blokschema uitleggen hoe accu, ESC's, motoren, flight controller en ontvanger samenwerken, en wat de gyro daarin terugkoppelt;
9. bij elke deelvraag in het logboek bewijs verzamelen door te kijken, te meten, te vragen en te maken, en het eigen antwoord daarop bijstellen;
10. de drone en het ontwerpproces presenteren langs de zes deelvragen, en elke ontwerpkeuze onderbouwen met bewijs uit het logboek.

---

## 4. Lesschema

| # | Datum | Theorie (30 min) | Practicum | Deliverable |
|---|---|---|---|---|
| 1 | di 1 dec | Rondleiding Summa · soldeerdemo | Kick-off; oefenprintplaat solderen (individueel) | Logboek gestart + werkende oefenprintplaat |
| 2 | di 8 dec | — | Excursie Frencken Europe B.V.: rondleidingen + Trial Day | Kijkkaart + vragen aan een expert in het logboek |
| 3 | di 15 dec | Multimeter | Doormeten; eigen motoren onderzoeken | Motorspecificatieblad |
| 4 | di 5 jan | Motoren | Eisen frame; Onshape start | Eisenlijst + eerste model |
| 5 | di 12 jan | Busjes draaien | Busjes draaien; frame definitief | Busjes + frame-bestand |
| 6 | di 19 jan | [Onshape / 3D-printen] | Frame monteren; onderstel ontwerpen | Frame gemonteerd + onderstel-bestand |
| 7 | di 26 jan | [Drone-elektronica] | Componenten solderen; doormeten | Elektronica gesoldeerd |
| 8 | di 2 feb | Programmeren drone | Configureren; bench test; onderstel monteren | Bench test OK |
| 9 | di 16 feb | [Vliegen: regels, pre-flight] | Testvlucht; presentatie voorbereiden | Vluchtlog + conceptpresentatie |
| 10 | di 23 feb | — | Presentaties | Presentatie + logboek |

Vakanties: kerstvakantie 19 dec – 3 jan; 9 feb geen les (voorjaarsvakantie).

**Doorlooptijd tussen de lessen.** Het frame moet op 12 januari definitief zijn zodat Summa het vóór 19 januari kan lasersnijden. Het onderstel gaat op 19 januari naar de 3D-printer en wordt op 2 februari gemonteerd. [Wie regelt dit en hoeveel tijd is nodig?]

---

## 5. Per les

### Les 1 · di 1 dec — Kick-off, rondleiding Summa en soldeeroefening
- **Theorie:** rondleiding Summa · soldeerdemo · docent [naam]
- Kick-off: duo's, de zes deelvragen als kompas, het logboek start. Rondleiding door Summa. Daarna soldeert elke leerling individueel een oefenprintplaat met diverse onderdelen; de duo-partner controleert vóór de batterij erin gaat. Dit staat los van de drone. Uitgewerkt in `lessen/les-01.md`.
- **Inleveren:** logboek gestart + werkende oefenprintplaat
- **Locatie:** Summa

### Les 2 · di 8 dec — Excursie Frencken Europe B.V.
- **Theorie:** geen; programma van Frencken (13:30–15:45): wie is Frencken, presentatie door twee hbo-studenten, rondleidingen productiehal en Engineering Lab, Machinefabriek, Trial Day (iets maken)
- Vóór het bezoek: tolerantie lezen en voorspellen; tijdens: kijkkaart en eigen vragen aan een expert; na: uitwerken in het logboek. Uitgewerkt in `lessen/les-02.md`.
- **Inleveren:** kijkkaart, gestelde vragen met antwoord, bijgestelde gokken in het logboek
- **Locatie:** Frencken; vanaf les 3 weer op Summa

### Les 3 · di 15 dec — Meten en motoren onderzoeken
- **Theorie:** hoe een multimeter werkt · docent [naam]
- Oefenprintplaat doormeten. Daarna de eigen motoren onderzoeken: maten, boorpatroon, gewicht, KV, aansluitingen. Dit is de input voor het frame.
- **Inleveren:** motorspecificatieblad per duo

*Kerstvakantie 19 dec – 3 jan*

### Les 4 · di 5 jan — Motoren en start frameontwerp
- **Theorie:** motoren · docent [naam]
- Uit de motorgegevens leidt elk duo de eisen voor het frame af (motorafstand, boorpatroon, propellerruimte, plaats van de elektronica). Start met tekenen in Onshape.
- **Inleveren:** eisenlijst frame + eerste Onshape-model

### Les 5 · di 12 jan — Busjes draaien en frame definitief
- **Theorie:** busjes draaien op de draaibank · docent [naam]
- Elk duo draait de busjes voor het eigen frame. Het Onshape-frame wordt afgerond en aangeleverd voor het lasersnijden uit aluminium. **Harde deadline.**
- **Inleveren:** busjes op maat + definitief frame-bestand

*Tussen les 5 en 6: Summa lasert de frames uit aluminium.*

### Les 6 · di 19 jan — Frame monteren en onderstel ontwerpen
- **Theorie:** [voorstel: Onshape voor 3D-printen / ontwerpen voor de printer] · docent [naam]
- Frame monteren met busjes en motoren. Onderstel ontwerpen in Onshape: de motoren moeten vrij blijven van hoog gras. Bestand naar de 3D-printer.
- **Inleveren:** frame gemonteerd + onderstel-bestand

*Tussen les 6 en 7: onderstellen worden geprint.*

### Les 7 · di 26 jan — Elektronica solderen
- **Theorie:** [voorstel: drone-elektronica — flight controller, ESC, accu, bedrading] · docent [naam]
- Alle dronecomponenten solderen en monteren op het frame. Elke verbinding doormeten met de multimeter vóórdat de accu erop gaat.
- **Inleveren:** elektronica gesoldeerd en doorgemeten

### Les 8 · di 2 feb — Programmeren en bench test
- **Theorie:** het programmeren van de drone · docent [naam]
- Drone configureren, motorrichting controleren, bench test zonder propellers. Onderstel monteren. Drone compleet.
- **Inleveren:** bench test OK, drone compleet

*9 feb geen les (voorjaarsvakantie)*

### Les 9 · di 16 feb — Testvlucht en voorbereiden presentatie
- **Theorie:** [voorstel: vliegregels en pre-flight check] · docent [naam]
- Testvlucht [waar, onder wiens toezicht?]. Aanpassingen na de vlucht. Presentatie voorbereiden langs de zes deelvragen.
- **Inleveren:** vluchtlog + conceptpresentatie

### Les 10 · di 23 feb — Presentaties
- **Theorie:** geen
- Elk duo presenteert drone, ontwerpproces en antwoorden op de deelvragen. [Aan wie: docenten, Summa, opdrachtgever?]
- **Inleveren:** presentatie + logboek

---

## 6. Producten en beoordeling (voorstel)

### Producten
- Logboek, elke les bijgewerkt, met bewijs bij de deelvragen
- Oefenprintplaat (les 1)
- Motorspecificatieblad (les 3)
- Onshape-bestanden frame en onderstel
- Werkende drone
- Presentatie (les 10)

### Beoordeling — wegingen als voorstel

| Criterium | Weging |
|---|---|
| Frameontwerp en tekening (Onshape) | 20% |
| Vakmanschap: busjes, montage, soldeerwerk | 25% |
| Werkende drone (bench test / testvlucht) | 20% |
| Logboek met deelvragen en bewijs | 20% |
| Presentatie | 15% |

---

## 7. Veiligheid

- **Werkplaats Summa** — de werkplaatsregels van Summa gelden altijd [door Summa aan te leveren]
- **Solderen** — afzuiging aan, bril op, hete punt nooit onbeheerd
- **Draaibank** — alleen na instructie, geen loshangende kleding of haar, bril op
- **Accu's** — nooit aansluiten vóórdat de bedrading is doorgemeten; opslag op ongeveer 3,8 V per cel
- **Motortest** — nooit met propellers erop
- **Vliegen** — [locatie, toezicht, regels]

**Werkregel: eerst controleren, dan pas spanning erop.** Vanaf les 3 hoort bij controleren ook doormeten met de multimeter.

---

## 8. Open punten (te bespreken)

1. ~~Excursie 1 december~~ Opgelost: de excursie is op 8 december naar Frencken Europe B.V. (les 2). Motorset: opgelost, elk duo krijgt in les 3 alle vier de motoren van zijn klasse (besloten 10 dec 2026).
2. Wie lasert de frames en print de onderstellen tussen de lessen, en hoeveel doorlooptijd is nodig? Het frame moet op 12 januari definitief zijn.
3. Welke vakdocent geeft welke theorie? Voor les 6, 7 en 9 is het thema nog een voorstel.
4. ~~Welke onderdelenset?~~ Besteld, zie [onderdelen.md](onderdelen.md). Nog open: configuratiesoftware (waarschijnlijk Betaflight) en welk duo welke droneklasse krijgt.
5. Is er een opdrachtgever die eisen stelt en de presentatie afneemt?
6. Waar en onder wiens toezicht wordt er gevlogen op 16 februari?
7. Beoordeling: wegingen akkoord? Beoordeelt Summa mee?

---

## Bijlage — eindtermen (concept, voor de docentenhandleiding)

> Volgens de projectstandaard horen de verantwoording en de alignment-tabel in de docentenhandleiding, niet in de leerlingpagina. In de PDF stonden ze nog in het concept. Ze staan hier zodat ze niet verloren gaan, en kunnen later naar `eindtermen-drones-koppeling.csv` en de docentenhandleiding.
>
> **Voorbehoud:** eindtermen worden over havo 4 en 5 samen afgesloten, niet per project. Wat hier Deels of Niet is, kan in een ander project worden afgesloten.

| Nr | Eindterm | Dekking | Waar in de reeks |
|---|---|---|---|
| **A — Loopbaanontwikkeling in praktijkgerichte opdrachten** ||||
| 1 | Praktijkgerichte opdrachten | Sterk | Hele reeks: planning met vaste data, logboek per les, één product |
| 2 | Interactie met externe opdrachtgevers | Deels | Summa is partner, geen formele opdrachtgever [nog te bepalen] |
| 3 | Context van externe opdrachtgevers | Sterk | Werkplaatsregels en omgang op een mbo-locatie (Summa, alle lessen behalve les 2) en bij een bedrijf (Frencken, les 2) |
| 4 | Ontwikkelen van interesses | Sterk | Rondleiding Summa (les 1), excursie Frencken (les 2), vakdocenten met eigen expertise |
| 5 | Ontwikkelen van kwaliteiten | Deels | Reflectie in logboek en presentatie; persoonlijk leerdoel toevoegen voor Sterk |
| **B — Programmaoverstijgende vaardigheden** ||||
| 6 | Sociaal handelen | Deels | Duo's in een gedeelde werkplaats |
| 7 | Samenwerken | Sterk | Duo's met één gedeelde drone, taakverdeling in logboek |
| 8 | Taalvaardigheden | Deels | Presentatie (les 10), logboek |
| 9 | Informatievaardigheden | Deels | Motorspecificaties opzoeken (les 3–4) |
| 10 | Reken- en wiskundige vaardigheden | Sterk | Maatvoering frame en boorpatroon (les 4–5), metingen (les 3, 7) |
| 11 | Digitale vaardigheden | Sterk | Onshape (les 4–6), 3D-print voorbereiden (les 6), programmeren (les 8) |
| 12 | Analytische denkvaardigheden | Deels | Foutzoeken met multimeter (les 3, 7), bench test (les 8) |
| 13 | Kritische denkvaardigheden | Deels | Ontwerpkeuzes frame en onderstel onderbouwen (les 4–6) |
| 14 | Creatief denken en handelen | Deels | Eigen frame en onderstel binnen de eisen van de motoren |
| **C — Werkvelden** ||||
| 15 | Werkvelden | Sterk | Industrie / mechatronica en mobiliteit (lucht); Summa, Frencken, vakdocenten |
| **D — Programmaspecifieke vaardigheden** ||||
| 16 | Onderzoeken | Deels | Motoren onderzoeken (les 3), testvlucht (les 9); onderzoeksvraag nog niet expliciet |
| 17 | STEAM | Deels | 3D-uitwerking frame en onderstel in Onshape |
| 18 | Maken van een prototype | Sterk | Frame, busjes, onderstel, elektronica; eigen tekening; presentatie |
| 19 | Kansen, risico's en gevolgen | Deels | Veiligheid accu, propellers, vliegregels (les 8–9) |
| 20 | Expert bevragen | Sterk | Vakdocenten Summa elke les; voorbereide vragen aan experts bij Frencken (les 2); hulpvragen in logboek |
| 21 | Processen | Deels | Werkvolgorde bouw en montage; planning naar vaste deadlines |
| 22 | Technologieën, technieken en materialen | Sterk | Lasersnijden aluminium, draaibank, 3D-printen PLA, solderen, multimeter |
| 23 | Vorm, functie en werking van systemen | Sterk | Motor, ESC, flight controller, accu; terugkoppeling gyro (les 4, 7–8) |
| 24 | Duurzame ontwikkelingsdoelen | Niet | Komt in deze reeks niet aan bod |

# webpk.nl — notities voor de bouwer

Omgezet uit het Claude Design-canvas "Webpk — website" zoals het op 13-12-2026 stond (vierde ronde), bijgewerkt op 15-12-2026.

## Pagina's

| Bestand | Pagina | Status in het canvas |
|---|---|---|
| `index.html` | Home | goedgekeurd; Belofte-v3, Product-v4 en Werkwijze-v3 nog ter keuze |
| `pakketten.html` | Pakketten + FAQ | goedgekeurd |
| `cases.html` | Cases | ter keuze |
| `over-ons.html` | Over ons | foto's 12-12 |
| `contact.html` | Contact | ter keuze |
| `kennismaking.html` | Kennismaking (zes vragen) | goedgekeurd |

Ontbreekt nog: casedetail (de kaarten linken naar `#`), privacy, voorwaarden, inloggen.

## Opbouw

- `assets/css/webpk.css`: de gedeelde stylesheet uit het canvas, ongewijzigd (alleen de fontpaden).
- `assets/css/onderdelen.css`: wat in het canvas nog inline staat (paginaovergang bij binnenkomen). De rest zit sinds deze ronde in `webpk.css`.
- `assets/js/webpk.js`: al het gedrag in één bestand.
- Header, footer, actiebalk, zwevende bel/WhatsApp-knoppen en het kennismaking-offcanvas staan op elke pagina in de HTML.
- De pagina scrolt in `.pagina` (100vh, overflow auto), net als in het canvas. In de bouw: gewoon het venster laten scrollen.
- Fonts: Hubot Sans (display) en Mona Sans (tekst), SIL Open Font License, zie `assets/fonts/LEESMIJ.txt`.

## Beweging

- Paginaovergang: binnenkomen fade 0,5 s + opschuiven 0,8 s; weggaan fade 0,22 s bij het indrukken van een paginalink. In de bouw: View Transitions.
- Header: sticky; na 8 px scrollen wijken de menu-items voor de hamburger, de menukaart groeit uit de knop. Sluit met Esc, de dim, of terug naar boven.
- Hero: video op 38% dekking (mobiel 854, desktop 1280), pauzeknop rechtsonder; de kopfoto opent in 1,1 s na 0,35 s.
- Belofte: voor-en-na van Mutekey Motors in een browservenster. Wisselt vanzelf als het in beeld is (oud 1,6 s, nieuw 2,4 s), schuine veeg van 0,7 s. Pauzeknop.
- Motorkap: op desktop wordt de stap die het midden van het scherm passeert actief en wisselt het beeld rechts. Mobiel geen scroll-effect: stap en beeld staan om en om onder elkaar en de editorvideo speelt daar altijd, helemaal in beeld. Op desktop speelt hij alleen bij stap 3.
- Werkwijze: vijf tabs, klik of pijltjes/Home/End.
- Cases: rode pill "Bekijk case" volgt de muis (alleen met muis), parallax ±7% op de foto's.
- Pakketten: wazige hero-video achter de kaarten; kaart 6 px omhoog bij hover.
- FAQ: één vraag tegelijk open.
- Kennismaking: elke knop met `data-kennismaking` opent het offcanvas met meteen de gegevens. De pagina `/kennismaking` heeft de zes vragen; één keuze gaat meteen door, "Wat moet er beter" en "Anders" met Volgende. Zonder JS gaan de knoppen naar `kennismaking.html`.
- Bij `prefers-reduced-motion` staat alle beweging uit; de voor-en-na staat dan stil op de nieuwe homepage.

## Voorbeeldinhoud (nog niet echt)

- Telefoon/WhatsApp is 06 25 12 53 59 (echt nummer, 15-12). Adres Garagestraat 12 Amersfoort en KvK 12345678 op Contact zijn ook fictief.
- Cases: Mutekey Motors en Auto Studio Beesd zijn echte dealers; Polderweg Occasions en Occasioncentrum Kade zijn verzonnen.
- Voorraadkaarten in Motorkap (auto's, prijzen, kilometers) zijn voorbeeld.
- Teksten tussen haken, zoals `[1 werkdag]`, `[45 minuten]`, moeten nog ingevuld worden.
- Formulieren versturen niets. In de bouw: één endpoint voor het offcanvas, de pagina en de footer, met een veld `bron`.

## Bekend

- Op 768 breed staat het hoofdmenu krap tegen het logo (de hamburger komt pas onder 760). Zelfde als in het canvas.
- Onder de footer staat een donkere strook: de wrapper van de zwevende knoppen heeft 40 px padding. Zelfde als in het canvas.
- Pakketten: alleen Automaat is te kiezen (geen handgeschakeld pakket meer: wij doen de aanpassingen, maar je kunt ze ook zelf doen). Op de Automaat-kaart wissel je tussen betalen per jaar (€ 799, bespaar € 101) en per maand (€ 75); het blijft altijd een jaarcontract, jaarlijks opzegbaar. Daarnaast staat een kaart "Sport+ — Binnenkort", en een uurtarief voor extra feedbackrondes staat op drie plekken (pakketkaarten, FAQ, werkwijze stap 2). De Hexon-kosten staan niet in de FAQ. Zo overgenomen uit het canvas op verzoek van Wal; nog af te stemmen met Rens.

# webpk.nl — notities voor de bouwer

Omgezet uit het Claude Design-canvas "Webpk — website" zoals het op 18-12-2026 stond.

## Pagina's

| Bestand | Pagina |
|---|---|
| `index.html` | Home |
| `pakketten.html` | Pakketten, vergelijking en FAQ |
| `cases.html` | Cases |
| `over-ons.html` | Over ons |
| `contact.html` | Contact |
| `kennismaking.html` | Kennismaking (zes vragen) |

Wat goedgekeurd is, staat niet in deze repo: dat beslist Rens.

Ontbreekt nog: casedetail (de kaarten linken naar `#`, de cursor zegt "Binnenkort"), privacy en voorwaarden (de links in de onderregel gaan nog nergens heen). Klantportaal linkt naar het bestaande portaal.

## Opbouw

- Gewone HTML, één stylesheet en één script. Geen inline stijlen, behalve de voortgangsbalk van de kennismaking (die zet het script).
- `assets/css/webpk.css`: tokens, basis en daarna één sectie per onderdeel (header, hero, belofte, motorkap, jaarbedrag, werkwijze, cases, actiebalk, footer, kennismaking, contact, pakketten).
- `assets/js/webpk.js`: al het gedrag.
- Knoppen staan als gewone tekst in de HTML (`<a class="wpk-knop">Tekst</a>`). Het script zet de letters los in een `.knop-rol` voor het rol-effect bij hover. De knop krijgt dan een `aria-label`. Zonder JS blijft het een gewone knop.
- Header, footer, actiebalk, zwevende bel/WhatsApp-knoppen en het kennismaking-offcanvas staan op elke pagina in de HTML. In de bouw: template parts.
- De pagina scrolt in `.pagina` (100vh, overflow auto), net als in het canvas. In de bouw: gewoon het venster laten scrollen.
- Eén scroll-luisteraar voor de hele pagina: header klein na 8 px, actiebalk na de eerste sectie, parallax op de casefoto's.
- Fonts: Hubot Sans (display) en Mona Sans (tekst), SIL Open Font License, zie `assets/fonts/LEESMIJ.txt`.

## Breekpunten

- Tot 760 px: mobiel.
- Tot 1024 px: hamburger in plaats van het menu (het menu past daar niet naast het logo).
- Jaarbedrag: vijf kaarten naast elkaar boven 1100 px, drie per rij tussen 761 en 1100, op mobiel swipe-kaarten.
- Vergelijking op Pakketten: tabel boven 900 px; daaronder één kolom met een schakelaar Standaardsite / Webpk.

## Beweging

- Paginaovergang: binnenkomen fade 0,5 s + opschuiven 0,8 s; weggaan fade 0,22 s bij het indrukken van een paginalink. In de bouw: View Transitions.
- Header: sticky; na 8 px scrollen wijken de menu-items voor de hamburger, de menukaart groeit uit de knop. Sluit met Esc, de dim, of terug naar boven.
- Knoppen: een vlak schuift schuin in, de letters rollen omhoog.
- Hero: video op 38% dekking (mobiel 854, desktop 1280), pauzeknop rechtsonder; de kopfoto opent in 1,1 s na 0,35 s.
- Belofte: voor-en-na van Mutekey Motors in een browservenster. Wisselt vanzelf als het in beeld is, met pauzeknop.
- Motorkap: op desktop wordt de stap die het midden van het scherm passeert actief en wisselt het beeld rechts. Mobiel staan stap en beeld om en om onder elkaar.
- Jaarbedrag: over de kaart "Ontwerp en bouw" gaat een glans zodra die in beeld is, om de 7 s, hooguit vier keer.
- Werkwijze: vijf tabs, klik of pijltjes/Home/End.
- Cases: rode pill "Binnenkort" volgt de muis (alleen met muis), parallax ±7% op de screenshots. Mobiel: hele screenshot, naam en labels eronder.
- FAQ: één vraag tegelijk open.
- Kennismaking: elke knop met `data-kennismaking` opent het offcanvas met meteen de gegevens. De pagina `/kennismaking` heeft de zes vragen. Zonder JS gaan de knoppen naar `kennismaking.html`.
- Bij `prefers-reduced-motion` staat alle beweging uit.

## Voorbeeldinhoud

- Cases: Mutekey Motors en Auto Studio Beesd zijn echte dealers, met een screenshot van hun site.
- Voorraadkaarten in Motorkap (auto's, prijzen, kilometers) zijn voorbeeld.
- Formulieren versturen niets. In de bouw: één endpoint voor het offcanvas, de pagina en de footer, met een veld `bron`. In de footer zijn naam en e-mail verplicht.

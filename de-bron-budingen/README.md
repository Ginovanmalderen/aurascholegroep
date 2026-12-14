# De Bron BaO – Budingen — schoolsite

Statische site (zeven pagina's, geen build-stap, geen externe requests) voor **De Bron BaO – Budingen**,
een school van Aura Scholen. Kleuter- en lager onderwijs, Linterseweg 10, 3440 Budingen (Zoutleeuw).
De map kan als geheel op shared hosting worden gezet.

## Bestandsstructuur

```
de-bron-budingen/
├── index.html            home (hero met het motto, drie pijlers, snel naar, locatie)
├── onze-school.html      verhaal, team, schoolbestuur, schoolraad, oudercomité Bronouders, CLB
├── schoolvisie.html      pedagogisch project en de vier projecten
├── praktisch.html        schooluren, opvang, afspraken, vakantierooster 2026-2027
├── inschrijven.html      afspraak, instapdata, aanmelden in Zoutleeuw, capaciteit
├── documenten.html       de vijf pdf's
├── contact.html          adres, kaart, opvang, CLB, schoolbestuur
├── README.md
└── assets/
    ├── css/aura-base.css systeem (niet hier wijzigen)
    ├── css/school.css    enkel de schoolspecifieke verschillen
    ├── js/aura.js        menu, tabs, scroll-reveal, jaartal
    ├── fonts/            Open Sans, zelf gehost
    ├── img/              logo's (kleur, wit, mono), favicon-set, kaart.jpg, HetgebouwDEBRON.jpg
    └── docs/             schoolbrochure, anti-pestbeleid, formulieren
```

## Tokens en componenten

Alle kleuren, maten en componenten staan in `assets/css/aura-base.css` (tokens bovenaan in `:root`:
`--oranje`, `--bruin`, `--warmwit`, `--r-*`, `--shadow-*`, …). De master staat in
`~/brand/aura-scholen/web/`; wijzig het systeem daar en kopieer daarna, nooit omgekeerd.
`school.css` bevat enkel: logohoogte, een eenkoloms hero (geen beeld), kleine foto, en
afbreekbare e-mailadressen in de teamkaarten.

## Waar de inhoud vandaan komt

- de oude Joomla-site (gvbsbudingen.be): schoolverhaal, schooluren, opvang, projecten, schoolraad,
  oudercomité, CLB, instapdata en de inschrijfprocedure;
- de schoolbrochure 2025-2026: team met klassen, directie en contactgegevens. De
  e-mailadressen zijn omgezet naar voornaam.naam@aurascholen.be (het domein @korzosg.be
  bestaat niet meer);
- de officiële Vlaamse vakantiekalender 2026-2027 (vlaanderen.be): vakantierooster;
- het schoolbestuur is vervangen door Aura Scholen vzw (niet meer "Sint-Paulus vzw"); enkel de voorzitter
  wordt genoemd.

**Beslist 27-10-2026 (Johan):** de site wordt gebouwd zoals de andere scholen, dus met het
gedeelde `aura-base.css`. Daarbij is één fout in de master gerepareerd: `.cta--band` zette
witte tekst op `--oranje` (#ff6e00, 2,8:1) en staat nu op `--oranje-600` (#cc4f02, 4,5:1).
Die reparatie is doorgevoerd in `~/brand/aura-scholen/web/aura-base.css` en in de kopie van
deze site. **Niet gesynct naar de andere scholen:** `de-oogappel-bubao` gebruikt dezelfde
band op zes pagina's en heeft dezelfde te lage verhouding. De knop `.btn--primair` (wit op
#ff6e00, 2,8:1) is bewust ongewijzigd: dat is de merkkleur van de groep.

## Bewust niet overgenomen

- de jaarkalender 2014-2015 en de kostenraming 2014-2015 (verouderd);
- de frigofiche 2024-2025 (verlopen);
- de opendeurposter van 7 maart 2026 (verlopen);
- de aanmeldtijdlijn 2026-2027 en de vrije-plaatsentabel van 23/05/2026 (verlopen);
- het contactformulier van de oude site (er is geen backend);
- de oudercontacten (data onbekend), een lijst "wat meebrengen" bij inschrijving (niet bevestigd) en een
  instellingsnummer van de school (niet gevonden; 6347/74 is het nummer van het schoolbestuur).

**Ook gerepareerd in de master (27-10-2026):** `web/templates/404.html` zette witte tekst op
#ff6e00 en maakte van élke link in de 404-pagina een oranje knop, ook de link in de voetregel.
De knoppen staan nu op #cc4f02 en alleen de links in de lijst zijn knoppen. Bestaande sites
krijgen die reparatie pas als hun 404 opnieuw gegenereerd wordt.

## Kaart

`assets/img/kaart.jpg` (1200×600) is een statische stitch van OSM-tiles op **zoom 17**, met het
merkteken op 50.864058, 5.094969 — het OSM-punt "GVBS De Bron, Linterseweg 10", bevestigd via
Nominatim. De coördinaten uit de Google-link van de oude site lagen ~110 m oostelijker; die zijn
dus niet gebruikt. Credit "Kaart © OpenStreetMap" staat in de pagina.

## Preview

```bash
cd ~/sites/de-bron-budingen && python3 -m http.server 8100 --bind 0.0.0.0 &
```

`http://192.168.111.2:8100/` (ZeroTier) of `http://192.168.1.116:8100/` (LAN). Poort 8100,
niet 8099 — daar draait de preview van ViaTienen.


## Beslist 27-10-2026 (Johan)

1. **Team** — publiceren zoals het staat, met de vermelding "Samenstelling volgens de
   schoolbrochure 2025-2026" boven het blok. Die vermelding staat er. Zodra de school de
   lijst van het lopende schooljaar doorgeeft, vervang je de namen én haal je de vermelding weg.
2. **Extra vrije dagen en studiedagen** — blijven weg. De pagina toont alleen de officiële
   vakantieperiodes 2026-2027, met de zin dat de school haar eigen vrije dagen en studiedagen
   via de jaarkalender meedeelt.
3. **Primaire knop** — blijft wit op `--oranje` (#ff6e00, 2,81:1). Dat is de merkkleur; de
   hele vloot gebruikt hem zo. Niet "repareren" zonder expliciete vraag van de klant.
4. **Synchroniseren van de systeemfixes** — alleen naar `de-oogappel-bubao` gedaan
   (27-10-2026): daar is `aura-base.css` gelijkgetrokken met de master (de CTA-band stond op
   dezelfde 2,8:1) en is de 404 opnieuw gegenereerd met de gerepareerde template. De andere
   scholen zijn **bewust niet** aangepast; hun 404's houden de oude template tot ze opnieuw
   gegenereerd worden. Back-up van vóór de sync: `~/sites/_backup/de-oogappel-bubao-20261027-1829.tgz`.

## Checklist vóór publicatie

1. Team controleren met de directie (de samenstelling komt uit de brochure 2025-2026; zie ook het schooljaar van de brochure).
2. Vrije plaatsen per leeftijd/leerjaar bevragen en bij de capaciteit zetten indien gewenst.
3. De extra vrije dagen en pedagogische studiedagen van de school toevoegen aan het vakantierooster.
4. De schoolbrochure en formulieren vervangen door die van het lopende schooljaar (nu 2025-2026).
5. De aanmeldperiode voor 2027-2028 invullen zodra de data bekend zijn.
6. Echte foto's van de school toevoegen (nu enkel het gebouw) en de hero eventueel aanpassen.
7. De schoolraadleden controleren (de oude site noemt "drie personen per geleding", maar vermeldt er twee).
8. SEO draaien: `python3 ~/brand/aura-scholen/web/seo.py` (eerst dry-run, dan `--write`), daarna `check_site.py`.
9. Uploaden is een aparte, bewuste stap.

## KORZO in de documenten

De pdf's op deze site zijn de eigen documenten van de school en zijn hier ongewijzigd
overgenomen. Sommige ervan vermelden nog de voormalige scholengemeenschap KORZO (schoolbrochure). Die documenten worden niet herschreven: ze zijn
wat de school heeft uitgegeven. Zodra de school een nieuwe versie aanlevert, vervang je het
bestand in `assets/docs/` en past niets anders aan.

Hetzelfde geldt voor het ondernemingsnummer (0410.414.621) en de vermelding RPR Leuven:
die staan in negen pdf's op de sites (schoolreglementen, brochures, het formulier medicatie,
een nieuwsbrief en het luizenactieplan). Ook die bestanden blijven zoals ze zijn — alleen de
webpagina's, `llms.txt` en de structured data zijn opgeschoond.


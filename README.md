# Wenteltrap generator

Parametrische generator voor een stalen wenteltrap met stalen treden, met 3D-weergave in de browser,
toetsing van de trapafmetingen en export naar IFC en DXF.

## Gebruik

Open `index.html` in een browser. Er is geen installatie of build nodig. De pagina laadt three.js en de
lettertypen van een CDN, dus er is een internetverbinding nodig.

- **Parameters** (links): straal en binnenstraal van de treden, looplijn, verdiepingshoogte, aantal optreden,
  draaihoek, starthoek, draairichting, uitvoering van de treden (staal of eiken), hoogte van de trede,
  stripbreedte van de bomen en leuninghoogte.
- **Onderdelen**: stootborden, vloer boven (ook transparant), binnen- en buitenleuning en looplijn.
- **Kolom KK250/10**: positie ten opzichte van het hart van de trap en de dikte van de vloeropbouw. Boven de
  kolom zitten een plaat van 16 mm, een liggende HEA160 langs de vloerrand en een hoeklijn van 12 mm; de
  bovenkant van de kolom volgt uit de verdiepingshoogte.
- **Console aan kolom**: kokers 100x100x8 haaks uit de kolomvlakken die naar de trap wijzen (bij een kolom
  in het trapgat zijn dat er twee), onder de treden door tot aan de buitenboom. De bovenkant ligt tegen de
  laagste trede op hun weg; waar een boom hoger ligt, vult een opstand het verschil. De onderste en de
  bovenste koker zijn los aan en uit te zetten.
- **Aanzichten**: 3D, bovenaanzicht en vooraanzicht.
- **Standaardwaarden herstellen** zet alle parameters terug.
- **Exporteren** (menu rechtsboven), steeds zonder de vloer; de bestandsnaam vermeldt staal of eiken:
  - *IFC compleet*: de trap met de kolom, de HEA160 en de hoeklijn onder de vloer.
  - *IFC alleen trap*: de trap zonder het bestaande staal (kolom, HEA160 en hoeklijn onder de vloer).
  - *IFC draadmodel trap*: de systeemlijnen van de trap als IFC-analysemodel
    (IfcStructuralAnalysisModel), met profielen en steunpunten: voetplaten en hoeklijn scharnierend,
    de aansluiting van de koker op de kolom ingeklemd.
  - *DXF 3D trap* en *DXF 3D compleet*: het 3D-model als DXF R2000 (3DFACE-vlakken, eenheid mm), met een laag per
    onderdeel; alleen de trap, of met kolom, HEA160 en hoeklijn onder de vloer.
  - *DXF draadmodel uitgebreid*: het draadmodel hieronder, plus op REF_-lagen de randen en onderdelen ter
    orientatie (boven- en onderkant van de bomen, omtrek van de treden, platen, ankers, leuning en de
    bestaande kolom en HEA160). De REF_-lijnen sluiten niet aan en zijn niet bedoeld om als staaf in te lezen.
  - *DXF draadmodel trap*: dezelfde systeemlijnen als 3D-lijnen in DXF (R2000, eenheid mm), met een laag per
    onderdeel en de steunpunten als punten. Bedoeld voor rekenpakketten die geen IFC-analysemodel inlezen.
  - Alle systeemlijnen lopen van knoop naar knoop uit een gedeelde knopenset; punten die binnen 50 mm van
    elkaar liggen worden samengevoegd. Zo sluiten de lijnen exact aan en is geen staaf korter dan 50 mm. De
    treden lopen rechtstreeks tussen de hartlijnen van de bomen. De referentielijnen zijn minstens 100 mm lang.

## Uitgangspunten

Volgens de controle door de constructeur:

- Totale diameter 3500 mm over de buitenkant van de bomen en een trede van 1200 mm tussen de bomen
  (straal treden 1735 mm, binnenstraal 535 mm), rechtsom omhoog, 270 graden, de bovenste trede op vloerhoogte.
- Bomen van strip 15x250; de 250 is de breedte haaks op de helling, verticaal gemeten is de strip breder.
- Treden met een breedte van 150 mm bij de binnenboom tot 250 mm bij de buitenboom, gemeten haaks op de
  tredeneus, in twee uitvoeringen: samengesteld uit staal 12 mm (bovenplaat met voor- en achterplaat), of
  eiken op een stalen strip van 12 mm, waarbij het eiken met een neusje over de kop van de strip valt zodat
  de trede van voren dikker oogt. Een antislipstrook per trede.
- Console koker 100x100x8, haaks uit de kolom KK250/10 onder de trap door tot aan de buitenboom, op een
  plaat van 250x200 met twee ankers. Standaard alleen de bovenste console.
- Handregel buis 42,4 mm op 1000 mm boven de tredeneuzen, balusters plat 60x12 op de bovenkant van de bomen
  gelast, gelijkmatig verdeeld met een vrije opening van hoogstens 100 mm. Geen knieregel of andere opstapmogelijkheid tussen 0,2 en 0,7 m.
- Onderaan staan de bomen op voetplaten van 250x300x20 op de constructievloer; bovenaan zitten ze vast
  aan een hoeklijn L100x100x10 langs de vloerrand, op de kanaalplaatvloer.
- Verdiepingshoogte 3750 mm, 18 optreden, vloeropbouw 330 mm (bovenkant kolom op 3240 mm).

## Controle

De controlestrook toetst optrede, aantrede op de looplijn, afstand van de looplijn tot de zijkant, breedte,
vrije hoogte en traphoogte aan Bbl tabel 4.26 (nieuwbouw), en de leuninghoogte (min. 0,85 m) en de opening
tussen de balusters (bol van 0,1 m) aan art. 4.21 en 4.22, naar keuze voor een woning, overige
gebruiksfuncties of een trap die uitsluitend voor ontvluchten dient.

De grenswaarden zijn overgenomen uit samenvattingen van de tabel, niet uit de officiele tekst.
Controleer ze op wetten.overheid.nl voordat je erop toetst.

## Beperkingen

- De generator rekent niet: de sterkte en stijfheid van de trap zijn door de constructeur bepaald.
- Koker en kolom zijn in het 3D-model hol gemodelleerd, zodat volumes en gewichten in de IFC kloppen.
- De IFC-geometrie bestaat uit driehoeksvlakken. Het bestand is bedoeld voor coordinatie en visuele
  controle, niet als productiemodel.

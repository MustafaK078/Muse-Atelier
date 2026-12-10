MUSE Atelier – 3MF Surface Selection Update (slope-following relief)

Deze versie bouwt voort op de 3MF Surface Selection Update.

Wijzigingen:
- Reliëf op gegenereerde letters wordt lokaal gecorrigeerd op basis van de helling van het onderliggende letteroppervlak.
- Daardoor volgt de reliëfhoogte de bolle en afgevlakte flanken beter en steekt deze minder als een rechtopstaande verhoging uit.
- Op geïmporteerde STL/3MF-objecten worden reliëfmotieven uitgelijnd met de lokale mesh-normalen.
- De bestaande optie Afvlakdiepte vanaf hoogste punt blijft afzonderlijk beschikbaar.

Technische beperking:
De lettergenerator gebruikt een hoogteveld. De normalecorrectie benadert daarom een reliëf-offset langs het oppervlak; bij zeer steile of bijna verticale delen wordt de correctie begrensd om pieken te voorkomen.

Installatie: vervang index.html in de GitHub-repository. Laat overige assets, zoals logo- en fontbestanden, staan.

Controle: JavaScript-syntax gecontroleerd. Browserweergave, slicer-import en fysieke print zijn niet gevalideerd.

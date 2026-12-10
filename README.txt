MUSE Atelier – 3MF Surface Selection Update (aangepaste versie)

Gebaseerd op de aangeleverde MUSE Atelier – 3MF Surface Selection Update.

Toegevoegd/aangepast:
- Lichte randbewuste smoothing van het basis-hoogteveld van gegenereerde letters. De preview gebruikt een lichte pass; de hoge exportkwaliteit gebruikt twee subtiele passes.
- SVG-patroonhoogte is genormaliseerd: de binnenvlakken krijgen een vaste reliëfhoogte en alleen de anti-aliased rand bouwt geleidelijk op. Dit vermindert grijswaarde-afhankelijke pieken.
- Nieuwe knop: Download 3MF met afzonderlijke onderdelen. Elk afzonderlijk mesh wordt als onderdeel in één 3MF-assembly opgeslagen. Bij geïmporteerde STL/3MF-objecten blijft de basisobjectmesh apart van de toegevoegde InstancedMesh-reliëfs, zodat deze delen in een slicer afzonderlijk kunnen worden geselecteerd.

Belangrijke beperking:
Bij gegenereerde letters worden automatische en SVG-reliëfs momenteel in dezelfde letterhoogtekaart verwerkt. De nieuwe 3MF-export kan die geïntegreerde geometrie niet achteraf betrouwbaar splitsen in een letterbasis en een aparte reliëfmesh. Voor die letters blijft Fuzzy Skin dus niet afzonderlijk per basis/reliëf instelbaar. Dit vraagt een volgende structurele aanpassing waarbij de letterbasis en reliëf vanaf de geometrie-opbouw apart worden gegenereerd.

Installatie:
1. Maak een back-up van je huidige index.html.
2. Vervang index.html in de GitHub-repository door het meegeleverde bestand.
3. Laat overige assets (zoals muse-logo.png en fonts) staan.
4. Open de app opnieuw of vernieuw de cache.

Controle:
- JavaScript-module gecontroleerd met node --check.
- Browserweergave, daadwerkelijke 3MF-import in Bambu Studio, slicing en fysieke print zijn niet uitgevoerd/gevalideerd.

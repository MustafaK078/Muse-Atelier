MUSE Atelier – update 3MF/STL, SVG-reliëf en gescheiden werkmodi

INSTALLATIE
1. Maak een backup van je huidige GitHub-repository.
2. Vervang de bestaande index.html door de index.html uit deze ZIP.
3. Laat bestaande projectbestanden, waaronder muse-logo.png en eventuele fontbestanden, in de repository staan.
4. Commit/push de wijziging en open daarna de GitHub Pages-site opnieuw. Op iPhone: herlaad Safari of sluit de geïnstalleerde webapp volledig en open opnieuw.

GEBRUIK
- Importeer een STL- of 3MF-bestand in het bovenste paneel. De app schakelt dan naar Object-modus en schakelt de tekst-/letterinstellingen uit.
- Voor een SVG-reliëf op een geïmporteerd object: gebruik Image-to-SVG en kies “Als reliëf”, of importeer een SVG en kies bij “Vorm van SVG-object” de reliëfmodus. De SVG wordt als verhoogde laag boven op het model geplaatst.
- Voor een zelfstandig SVG-object: importeer een SVG of kies “Als object” in Image-to-SVG. De Oppervlakte-reliëf-instellingen blijven actief.
- Gebruik de knoppen “Letters” en “Object” om tussen de letterontwerper en het laatst geladen object te wisselen.

LET OP
- Een SVG-reliëf op een geïmporteerd STL/3MF-model is een verhoogde laag boven het hoogste Z-vlak. Het wordt nog niet automatisch om een gebogen of organisch oppervlak heen gewikkeld.
- De iOS-bestandslezing gebruikt FileReader voor zowel STL als 3MF. De code is syntactisch gecontroleerd, maar niet op een fysieke iPhone/iPad getest.
- De 3MF-import gebruikt JSZip via jsDelivr; hiervoor is een internetverbinding nodig.

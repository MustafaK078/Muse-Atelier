MUSE Atelier – 3MF Surface Selection Update (fixed)

Vervang de index.html in je GitHub-project door dit bestand. Laat overige assets, zoals logo en fonts, staan.

Wijzigingen: herstel van de afvlakfunctie (onjuiste variabelenaam veroorzaakte runtimefout), afvlakking vanaf de hoogste reliëftop voor SVG en andere hoogtekaartreliëfs, en instelbare binnen-/buitenrandmarges voor reliëfs op 2D-letter/SVG-hoogtekaarten.

De randmarges zijn niet toegepast op willekeurige geïmporteerde 3D-meshes; daarvoor is aparte geometrische randdetectie nodig. JavaScript-syntax gecontroleerd; browserweergave en fysieke print nog niet getest.

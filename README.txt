MUSE Form – Smooth Geometry & SVG Relief Update

Installatie:
1. Maak een back-up van je huidige index.html.
2. Vervang index.html in je GitHub Pages-repository door deze index.html.
3. Laat overige projectbestanden (zoals fonts en eventuele assets) ongewijzigd staan.

Wijzigingen:
- Fijnere, adaptieve rasterresolutie voor de lettergeometrie (met pixel-limiet om grote modellen beheersbaar te houden).
- SVG-reliëf gebruikt een vlakke, begrensde hoogte; alpha/grijswaarden bepalen alleen de zachte overgang aan de rand.

Controle:
- JavaScript-module syntax gecontroleerd met Node.js.
- Browserweergave, daadwerkelijke STL-export en fysieke print nog niet gevalideerd.

MUSE Atelier – SVG vlak reliëf v4

Vervang de bestaande index.html in je GitHub repository door deze index.html.
Laat overige projectbestanden, zoals logo's en fonts, staan.

Wijzigingen:
- SVG-reliëfs gebruiken bilineaire alpha-sampling in plaats van nearest-pixel sampling.
- De hoogte van het SVG-binnenvlak is constant en wordt niet langer gemoduleerd door de lokale letterhoogte.
- Alleen de antialiasrand loopt geleidelijk over naar het basisoppervlak.
- Dezelfde aanpak is toegepast op handmatig geplaatste SVG's en herhalende custom SVG-patronen.

Controle:
- JavaScript module syntax gecontroleerd met node --check.
- Browserweergave, export en fysieke print nog niet getest.

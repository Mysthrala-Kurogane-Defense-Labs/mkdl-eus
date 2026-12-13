# MKDL euskaraz

Euskarazko landing-a: https://mkdl.eus/.
Jatorria: Mysthrala-Kurogane-Defense-Labs/mysthrala-kurogane-defense-labs.github.io.
Diseinua eta marka mantendu dira. Lege-orriak eta adibideko dokumentuak gaztelaniaz daude, esteketan adierazita.

## Argitaratzea

GitHub Pages, main adarreko Actions workflow-aren bidez. Cloudflare DNS.
`py -3 scripts/package-site.py --target github` komandoak fitxategi publikoak, estekak eta aingurak egiaztatzen ditu.
`wrangler.jsonc` prestaketa alternatiboa da; ez da ekoizpeneko hedapena.

## 2026-11-05

Erabiltzaileak euskarazko bertsioa, erakundeko biltegia eta mkdl.eus domeinuko hedapena baimendu ditu.
Cloudflare zona aktiboa eta web DNS erregistrorik gabe egiaztatu da.
Wrangler autentifikazioa iraungita dago; cf saioak DNS baimenak ditu, Workers idazketa-baimenik gabe.
Hedapena GitHub Pages bidez egiten da. Ez da posta edo bestelako zerbitzurik aldatu.

## 2026-12-13

Euskarazko orriak: index.html, zerbitzuak.html, dokumentazioa.html, ot-check.html eta segurtasun-probak.html. Estiloak: assets/zerbitzuak.css. Barlow letra-tipoaren lizentzia assets/fonts/OFL.txt fitxategian dago.
Prezioak aldatzean, eguneratu katalogoa eta zerbitzu bakoitzaren orria, assets/MKDL-Zerbitzuak.pdf, index.md eta llms.txt. Alderatu mkdl.jp guneko prezioekin. Ez exekutatu aurreko lokalizazio-scriptak orri berrien gainean.


## Catálogo bilingüe / Katalogo elebiduna

La fuente común está en el repositorio mysthrala-kurogane-defense-labs.github.io, en scripts/catalog. Edita prices.json, es.json, eu.json y las plantillas. Desde ese repositorio, con ambos checkouts actualizados, ejecuta `python3 scripts/catalog/build.py . ../mkdl-eus` (Python 3.11+, WeasyPrint 70.0 y DejaVu Sans para generar los PDF). Revisa las dos salidas y publica ambos cambios juntos. Cada repositorio valida su manifiesto en el empaquetado. Las páginas estáticas se sirven sin dependencias.

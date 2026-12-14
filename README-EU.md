# MKDL euskaraz

[mkdl.eus](https://mkdl.eus/) webguneak dokumentuen berrikuspena, OT Check eta softwarearen segurtasun-probak azaltzen ditu. Kontsultak eta aurrekontu-eskaerak onartzen dira. Enkargu bakoitza idatziz baieztatzen da, irismena, lana egiteko aukera eta estaldura profesionala kontuan hartuta.

## Edukia eta marka

Lege-orriak, baldintzak, erantzunaren adibidea eta zuzendaritzarako laburpena euskaraz daude. OT Check zerbitzuaren txosten osoa eta adibideetako fitxategiak gaztelaniaz daude. Zerbitzuen katalogoa euskaraz dago, `assets/MKDL-Zerbitzuak.pdf` fitxategian. Goiburuko MKDL siglak behin-behinekoak dira. Jatorrizko logotipo osoa orri-oinean dago. Barlow letra-tipoaren lizentzia `assets/fonts/OFL.txt` fitxategian dago.

## Aldaketak eta egiaztapenak

Bi webguneen iturriak mkdl.jp gunearen biltegiko `scripts/catalog/` direktorioan daude. Editatu `eu.json`, `eu/` karpetako testuak eta bi hizkuntzetako txantiloiak. Prezioak `prices.json` fitxategian daude. Jarraitu [bi webguneak sortzeko eta egiaztatzeko urratsei](README.md). Ez erabili lokalizazio-script zaharrak.

```powershell
py -3 scripts/package-site.py --target github
py -3 scripts/package-site.py --target cloudflare
```

Tokiko egiaztapenak ez du webgunea argitaratzen. GitHub Pages zerbitzuak `main` adarreko workflow-a erabiltzen du.

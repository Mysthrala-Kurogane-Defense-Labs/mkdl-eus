# MKDL euskaraz

[mkdl.eus](https://mkdl.eus/) webguneak dokumentuen berrikuspena, Zibersegurtasun industrialaren diagnostikoa eta softwarearen segurtasun-probak azaltzen ditu. Kontsultak eta aurrekontu-eskaerak onartzen dira. Enkargu bakoitza idatziz baieztatzen da, irismena, lana egiteko aukera eta estaldura profesionala kontuan hartuta.

## Edukia eta marka

Lege-orriak, baldintzak, erantzunaren adibidea eta zuzendaritzarako laburpena euskaraz daude. Diagnostikoaren 15 orrialdeko txostena, 15 froga-fitxak, matrizeak, A01, A02 eta A04 baldintza-agiriak eta konexiorik gabe irakurtzeko paketea ere euskaraz daude. Zerbitzuen katalogoa euskaraz dago, `assets/MKDL-Zerbitzuak.pdf` fitxategian. Goiburuko MKDL siglak behin-behinekoak dira. Jatorrizko logotipo osoa orri-oinean dago. Barlow letra-tipoaren lizentzia `assets/fonts/OFL.txt` fitxategian dago.

## Aldaketak eta egiaztapenak

Dokumentuen berrikuspenaren ZIP fitxategiko 03 karpetan lantegiak baimena eta itxiera jasotzeko orria du, DOCX eta TXT formatuetan. A04 karpetan mantentzaileari prezioa eta data eskatzeko eredua dago, testu arruntean. Egiaztatu diagnostikoaren paketeko eskaerarekin bat datorrela. Diagnostikoaren A04 karpetan aurrekontua eskatzeko eredua dago, Word formatuan eta testu arruntean. A04 ereduan, eskatu fase bakoitzaren prezioa eta planaren, probaren eta akta sinatuaren datak. Jarraipen-orrian, erabili errenkada bana ekintza, prozesu eta hornitzaile konbinazio bakoitzeko. Bereizi aktiboa eta objektuaren IDa kopia bakoitza bere aldetik itxi ahal izateko. Bereizi errenkada bakoitza ixteko eskatutako froga eta jasotakoa. Diagnostiko zabalduaren 10. asteko adibidean bi hornitzaile ageri dira, eta errenkada bakarra dago itxita. Bereizi berrikuspen-data eta hurrengo barne-egiaztapenarena. Azken hori egiteke dagoen errenkadan bakarrik ageri da. OR24ren egoera A02ko sarbideen egiaztapenari dagokio. Bete Wordeko baimen-orriaren 18 eremuak, PGP hatz-marken egiaztapena eta posta zifratuaren proba barne, eta A04 ereduaren 13 eremuak tokiko kopia batean fikziozko datuekin eta egiaztatu aldaketak gorde direla fitxategia berriro irekitzean. Softwarearen 03 karpetan EJ-SW-002 kasua, haren CSV erregistroa eta C-02 puntuaren egiaztapena daude. Bereizi froga aurkeztu duena, barne-alderaketa egin duena, MKDLren izenean egiaztatu duena, eranskina sinatu duena eta bidalketa baimendu duena. EJ-SW-001 kasuak bere eranskina du. Ziurtatu dokumentuen berrikuspenaren deskargan eta ZIP fitxategiko aurkibidean gaztelaniazko paketearen esteka dagoela.

Jatorrizko agiria ikusteko baimena lehen atalean jasotzen da eta zatia partekatzekoa bigarrenean. Dokumentuen eta diagnostikoaren ZIP fitxategietan, egiaztatu bazkideentzako DEC fitxaren hamar eremuak. EJ-AC-001 galdetegian P-02 egiaztatzeke dago. Homologazio-fitxak lege-oharreko datuak erabiltzen ditu eta 00 karpetan dago, fikziozko kasuetatik bereizita. Jaso DEC fitxan erosleak aktari emandako erantzuna. Dokumentuen 03 karpetako PLAN fitxan egiaztatu hamar eremuak, epeak, falta diren frogak eta kostuak barne. Bereizi azken jatorrizko agiriaren kontsulta eta baimendutako zatien harrera. CO-001eko hiru errenkadek CONT-01 erreferentzia izan behar dute. Egiaztatu CO-001 galdetegian kopiek ez dutela leheneratzea edo haren iraupena frogatzen. Aurrekontua sinatzeak ez du zatia ateratzeko baimenik ematen. Zehaztu sinatzean nork eskatuko duen ezabaketaren egiaztagiria.

OT paketeko Baldintza-agiriak karpetan, egiaztatu A01 eta A02 ereduen hamar eremuak eta testu arrunteko kopiak. E11 esportazioak ez du iraungitze-data jasotzen. SW paketeko 04 karpetan eroslearentzako EXT eredua bakarrik dago. Egiaztatu EXT ereduak eta eranskinak L-17-V1 fitxa eta X-17-V1 PDFa aipatzen dituztela C-02 egiaztatzean. 05 karpetako EJ-SW-003 fikziozko kasuak bi lantegiren datuak bereizteko proba eta S-02ren egiaztapena erakusten ditu 4.1.1 bertsioan. Bereizi C-02 zuzenketaren arduraduna eta helburu-data bidaltzeko baimenetik.

Diagnostiko zabalduan, egiaztatu 10. asteko ACT-MEC-017 akta itxitako errenkadan soilik ageri dela. Alderatu 3.2 bertsioko DIR eta TEC txostenak erregistroarekin eta 3.2.1 bertsioko eranskinarekin. Egiaztatu zer entregatzen den aurkikuntzarik ez badago.

Bi webguneen iturriak mkdl.jp gunearen biltegiko `scripts/catalog/` direktorioan daude. Diagnostikoaren txostenaren itzulpena `ot-eu.json` fitxategian dago. Editatu `eu.json`, `eu/` karpetako testuak eta bi hizkuntzetako txantiloiak. Prezioak `prices.json` fitxategian daude. Jarraitu [bi webguneak sortzeko eta egiaztatzeko urratsei](README.md). Ez erabili lokalizazio-script zaharrak.

```powershell
py -3 scripts/package-site.py --target github
py -3 scripts/package-site.py --target cloudflare
```

Tokiko egiaztapenak ez du webgunea argitaratzen. GitHub Pages zerbitzuak `main` adarreko workflow-a erabiltzen du.

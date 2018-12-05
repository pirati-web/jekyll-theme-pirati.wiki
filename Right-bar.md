# Right bar
Informační boxy v pravé třetine stránky fungují ve většině layoutu.
Pro zapnutí uveďte v hlavičce které right bary chcete použít v jakém pořadí např:
```
rbar: 
    - fb
    - tw
    - video
```
## Facebook (fb)
Zobrazí facebookovou stránku (nikoliv skupinu) která je uvedená v `_config` jako `facebook.profilePageName`.
## Twitter (tw)
Zobrazí twitter účet, který je uvedený v `_config` jako `facebook.profilePageName`.
## Youtube (video)
Do stránky vloží jedno video nebo playlist.
Nejdřív [získejte odkaz](https://support.google.com/youtube/answer/171780?hl=en)
Rbar se nastavuje v hlavičce. `title` a `button` jsou nepovinná. Vyplně právě jedno id nebo playlist podle toho jestli chtce vložit konkrétní video nebo vždy první z daného channelu.
```
youtube:
  id: 5f0-nQLHHM4 
  #playlist: PLKqQxo2sZ8NfKKow6zTMyVZF7jfzpIMw9
  title: "Video"
  button:
    url: "https://www.youtube.com/user/CeskaPiratskaStrana/videos"
    title: "Další videa"
```
## Koordinátoři dobrovolníků (kodo)
Zobrazí profily všech lidí, kteří maji v profilovém souboru v hlavičce 
```
categories:
  - kodo
ordkodo: 1 # nepoviné
```
Seřazení jsou podle `ordkodo`
## Fotka (foto)
Jednoduše zobrazí fotku uvedou v `img:`. Mimochodem fotka uvedená v `img:` je ta která se zobrazí ve facebookovém náhledu, když sdílíte danou stránku.
## Garant (garant)
U programových postů zobrazí garanta. Oproti rbaru kodo umí zobrazit pouze jednoho člověka a má jiný design.
## Přehled lidí (people)
Zobrazí několik náhodně vybraných lidí z `_people`.
## Kontakty (person_contact)
Zobrazí kontakty dané osoby. Umí pracovat i s asistenty. Příklad maximálního využití:
```
asistenti:
  - name: Mgr. Věra Marušiaková
    position: Asitentka
    mail: vera.marusiakova@pirati.cz
mail:
  - aktivni.priznivec@pirati.cz
mob:
  - +420 777 123 456
profiles:
  facebook: https://www.facebook.com/uzivatel.na.fb  # pokud nema, staci smazat tuto radku
  googleplus: https://plus.google.com/+uzivatel.na.googleplus
  twitter: https://twitter.com/uzivatel.na.twitteru
  blog: http://blog.aktualne.cz/blogy/lukas-wagenknecht.php
  web: https://lukaswagenknecht.cz/
  forum: #aktuálně se nepoužívá se nikde
  github:       https://github.com/kedrigern/
  wikipedia: # aktuálně se nepoužívá nikde
  report: https://forum.pirati.cz/poslanci-f884/reporty-olgy-richterove-t38991.html # Report poslance
gT
office:
  - address: Jiřího náměstí 39, 290 33  Poděbrady
    name: Poslanecká kancelář
    opening: "Pondělí 14:00 - 18:00, objednání návštěvy: kancelar-podebrady@pirati.cz nebo 778 111 462. Dne 18. 6. je z pracovních důvodů kancelář mimo provoz."
```
## Přehled programových bodů (program)
Čte data z  `_data/campaigns.yml` a hlaviček souborů v `_program/*` a částečně i stránky kde jsou požité. Lze rozšířit o informace dole přepsáním souboru `_includes/right-bar/bar_program.html`.
## Nevyužáviané deprecated
`bar_textbox`
## Vlastní rbar
Samotný rbar uložte do soubru `_includes/right-bar/[your_name]`. Pro inspiraci hledejte v [thema](https://github.com/pirati-web/jekyll-theme-pirati/tree/master/_includes/right-bar)
Pro zapnutí je třeba jej ještě zminit v `_includes/right-bar/custom-bars.html` kam přidáte řadky jako:
```
{% if include.rbar == 'intentionMapLink' %}
    {% include right-bar/intention-map.html %}
{% endif %}
```

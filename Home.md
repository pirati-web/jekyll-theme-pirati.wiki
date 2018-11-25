
Tady vznikne přehled vychytávek `jekyll-theme-pirati` a zároveň návod jak vyrobit stránsku na thematu pokud potřebujete složitějši operace než jen přiohnout `example.pirati.cz`

# Layouts
* `blank.html` je pro neuprovenou stránku a používá se např v api.
* `default.html` obsahuje celostránkové metadata i menu a patičku dole
* `blank-article.html` je default rozšířený o [rbar](#right-bar) a [article-boxes](article-boxes), používá se pro stavbu dalšich layoutu, nedoporučuji ho používat ve vašich webech, raději volte `page.html`
* `page.html` je záhladním kamenech pro vlastní strány jako je "O nás!" "Otevřenost" "Připojte se", přehledy programových bodů. tj stránky jednoučelové, které nemaji vlastní layout
* `members.html` vyrábí stranku /lide/ TODO nastavení
* `contacts.html` vyrabí stránku /kontakty/ TODO nastavení
* `post.html` vyrabí standartní aktualitu či tiskovku
* `communal-election.html` vyrábí stránku kde levé 2/3 zabírá kantidátka a pravou třetinu programové body TODO
* `person.html` vyrábí stránku konkrétního člověka
* `program.html` stránka programového bodu
* `taglist.html` vyrábí stránku /tags/ na kterou se dosáváte klikáním na tagy s tiskovek
* [`regions.html`](#regions) vyrábí rozcestník regionů
* `compress.html`, `home.html`, `redirect.html` deprecated, provděpodebně nikde nepoužité

## Regions

Layout vychází z volebního rozcestníku Pardubického kraje. 
Informace o regionech lze zadat dvojím způsobem
* položka `regions` v hlaviče viz.
[ukázka](https://github.com/pirati-web/jekyll-theme-pirati/blob/master/regiony/index.html) 
* soubor `regions.yml` v `_data`

Pro každký region můžete (a nemusíte) vyplnit náledující body:
```
  locality: Svitavy #název lokality
  link: https://www.piratisvitavy.cz/
  programLink: https://www.piratisvitavy.cz/volebni-program/
  candidateListLink: https://www.piratisvitavy.cz/kandidati/
  candidateListWithProgramLink: komunalni-volby/svitavy/ #zadává se relativní url tj vše co je za `.cz/`
  coa: https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Svitavy_znak_2.jpeg/394px-Svitavy_znak_2.jpeg
```
Adresu městckého znaku `coa` získáte tak že dané město najdete na wiki, kliknete na jeho znak, vpravo dole dáte sdílet, následně vložit a z html vezmete odkaz začínajíci `upload`.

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


## TODO spousta neuvedených rbaru

## Vlastní rbar

Samotný rbar uložte do soubru `_includes/right-bar/[your_name]`. Pro inspiraci hledejte v [thema](https://github.com/pirati-web/jekyll-theme-pirati/tree/master/_includes/right-bar)

Pro zapnutí je třeba jej ještě zminit v `_includes/right-bar/custom-bars.html` kam přidáte řadky jako:
```
{% if include.rbar == 'intentionMapLink' %}
    {% include right-bar/intention-map.html %}
{% endif %}
```

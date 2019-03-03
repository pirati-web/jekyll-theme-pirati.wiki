* `blank.html` je pro neuprovenou stránku a používá se např v api.
* `default.html` obsahuje celostránkové metadata i menu a patičku dole
* `blank-article.html` je default rozšířený o [rbar](right-bar) a [article-boxes](article-boxes), používá se pro stavbu dalšich layoutu, nedoporučuji ho používat ve vašich webech, raději volte `page.html`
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

## Person
Zobrazuje profil jednotlivého člověka, slouží na vykreselení lidí z _people.
V hlavičle lidí je větši množství dat, z nichž některé jsou pro vykreslení té profilové stránky a mnohe jsou využity jinde po webu.
Maximální využití možností je vidět [zde](https://github.com/pirati-web/jekyll-theme-pirati/edit/master/_people/aktivni-priznivec.md)

## Kontakt
Samotný obsah souboru s layoutem contact se vykreslí do pravého horního rohu. Pozor nepoužívejte MD nadpisy, ale ty co jsou v příkladu aby vypali stejně jako další na stránce.

Vpravo nahoře je tabulka určená v _config.yml tam si můžete měnit i řádky.

Vlevo dole jsou kontaní osoby ty jsou dány přímo u těch lidí v `_people`. Můžete mít rozdělený kontakt pro dobrovolní a media př je v Praze.

Vpravo dole je kontaktni adresa - ta se bere buť z _config nebo z hlavičky a v hlavičce jde její zobrazení vypnout.


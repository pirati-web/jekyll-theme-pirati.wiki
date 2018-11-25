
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
* `compress.html`, `home.html`, `redirect.html` deprecated, provděpodebně nikde nepoužité

[rbar](#rbar)
# Right bar
Informační boxy v pravé třetine stránky.

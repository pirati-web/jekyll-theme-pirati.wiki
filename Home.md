
Tady vznikne přehled vychytávek `jekyll-theme-pirati` a zároveň návod jak vyrobit stránsku na thematu pokud potřebujete složitějši operace než jen přiohnout `example.pirati.cz`

# Layouts
* `blank.html` je pro neuprovenou stránku a používá se např v api.
* `default.html` obsahuje celostránkové metadata i menu a patičku dole
* `blank-article.html` je default rozšířený o [rbar](rbar) a [article-boxes](article-boxes), používá se pro stavbu dalšich layoutu, nedoporučuji ho používat ve vašich webech, raději volte `page.html`
* `page.html` je záhladním kamenech pro vlastní strány jako je "O nás!" "Otevřenost" "Připojte se", tj stránky jednoučelové které nemaji vlastní layout
* `members.html` vyrábí stranku /lide/ pomocí TODO odkaz na příklad
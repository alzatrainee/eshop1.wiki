

![](https://github.com/alzatrainee/eshop1/blob/master/Documentation/CatalogService.png)

Tento modul slouží k zobrazování zboží katalogu.

Relevantní informace získáváme z databáze pomoci Entity Frameworku.

Dále modul zobrazí katalog samotný s relevantními informacemi. Mezi relevantní informace patří:

- název produktu
- firmu produktu
- cena
- obrázek

Každý produkt bude mít i několik funkcí:

- možnost přidat si produkt do WishListu
- přidání zboží do nákupního košíku
- Detaily produktu

Katalog má ještě možnost filtrovat zobrazované zboží podle:

- ceny

- velikosti

- výrobce

- barvy

- oblíbenosti

Filtrace podle oblíbenosti se může v průběhu fungování webu měnit, protože filtrujeme podle toho, kolikrát je daný produkt uložen u uživatelů ve WishListu.

V tomto modulu také pracujeme s komentáři k produktu. Komentáře můžou přidávat pouze registrovaní uživatelé. Na komentáře je možné i odpovídat a přidávat like nebo dislike danému komentáři a to se provádí RealTime.
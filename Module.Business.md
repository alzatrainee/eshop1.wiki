
![](https://github.com/alzatrainee/eshop1/blob/master/Documentation/BusinessService.png)

V tomto modulu máme entity, které pracují s košíkem, ukládají historii objednávek, pracují s like a přidávají produkty do WishListu
Máme tu entitu košíku, do které se uloží produkt z katalogu a dále se s ním pracuje v orderu. Dále tu máme entitu, do které se uloží všechny produkty z košíku, potom co uživatel dokončil objednávku.

Pro provádění like a dislike v komentářích používáme entitu Comment_like, která se provádí RealTime. 

Dále tu propojujeme tabulku Usera a Product pro přidání produktu do WishListu uživatele. Uživatel si může jednotlivé produkty z WishListu prohlédnout nebo odstranit z profilu uživatele.


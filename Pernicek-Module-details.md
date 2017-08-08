Každý nový modul má definovanou strukturu složek, která nám pomůže logicky rozdělit jednotlivé části modulů. Primární složky, které se starají o zapouzdření každého z modulů jsou Configuration a Extensions.

Složka **Configuration** obsahuje objekt, zastřešující vstupní proměnné do modulu. Typicky se přes tuto konfiguraci předává „connection string“ do databáze.

Složka **Extensions** obsahuje objekty zajišťující „nainjectování“ jednotlivých implementací pro IOC kontejner a použití jednotlivých „middlewares“ pro potřeby modulu.

Další složky pak vyjadřují horizontální rozdělení modulu do vrstev. První vrstvou je databáze a je reprezentována složkou Sql, která obsahuje veškeré potřebné SQL skripty pro daný modul.

Vyšší vrstva v horizontálním rozdělení je **Dal** vrstva. Tato složka pak obsahuje všechny C# reprezentace databázových objektů neboli Entit. Tyto entity jsou POCO objekty, které nemají implementovánu žádnou logiku. Tyto objekty by tedy měly být co nejjednodušší a měly by přesně kopírovat navržené databázové tabulky/entity. Další složka obsahuje repozitáře, které pro tyto objekty zajišťují logiku načítání, ukládání, mazání a aktualizování. Dal vrstva je implementována záměrně přes interface jednotlivých repositářů, a to z toho důvodu, že je velice jednoduché následně vytvořit novou implementaci, která například bude používat EntityFramework či jiný ORM mapper. Stačí pak změnit jen cestu k dané implementaci v souboru ServiceExtension.cs a celý modul bude najednou používat zcela jiný přístup k datům, bez nutnosti změny jiných částí kódu.

V **Business** adresáři je pak uvedena služba, zapouzdřující všechny UC (Use-case) pro daný modul. Právě přes tuto třídu bude s modulem komunikovat zbytek aplikace, neboli právě tato služba bude reprezentovat Facade pattern pro daný modul.
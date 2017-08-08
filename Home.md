# Home
# Úvod
Tento dokument slouží jako dokumentace k projektu "IT Trainee". Je zde popsán business problém a zároveň návrh a architektura řešení. Dokument je rozdělen do několika kapitol, podle standardního procesu vývoje, kdy se na začátku projektu shromáždí požadavky od zadavatele (referenta) a rozdělí se podle FURPS+. Následně se požadavky předají analytikovi, který povede technologicky nezávislou analýzu „High-level“ pohled na dané řešení, zjistí integrační dopady a navrhne rozdělení aplikace do logických celků z pohledu business problému. Následně si analýzu převezme software architekt, který zajistí rozpad analýzy do jednotlivých celků, stanoví hlavní rozdělení aplikace z pohledu technologií a určí pomocí kterých technologiích (pokud nebylo zadáno již v požadavcích) se bude projekt realizovat. Následně jsou popsány implementační kroky a případně popsány nestandardní způsoby implementace. Nakonec bude popsán krok testování a nasazení.

# Požadavky
## FURPS+
**Functionality**

Požadavky na funkcionalitu.
* Přihlašování uživatelů
* Odhlašování uživatelů
* Změna údajů uživatele

**Usability**

Požadavky na použitelnost.
* Jedná se o základní eshop, takže hlavním požadavkem je jednoduchost používání. Z pohledu architektury je požadováno, aby bylo řešení snadno rozšiřitelné, jelikož se plánuje v budoucnu eshop rozšířit o další funkčnosti.

**Reliability**

Požadavky na spolehlivost.
* Eshop musí splňovat požadavky na dostupnost SLA 99.5%.

**Performance**

Požadavky na výkon.
* Eshop musí být schopen odbavit alespoň 10 klientů najednou.

**Supportability**

Požadavky na spravovatelnost.
* Eshop nemusí být lehce spravovatelný, není tedy zapotřebí žádný admin modul.

**Plus**

Další požadavky.
* Eshop nesmí vybočovat od zaběhnutých standardů pro eshopy. Není tedy žádoucí snažit se vymyslet převratnou variantu eshopu (kulatá varianta atd.), ale použít standardní komponenty. (Výpis, detail atd.)

# Analýza
Ve fázi analýzy se převádí business požadavky od zadavatele do ucelené formy v podobě UML diagramů. Objekty/Entity vytvořené ve fázi analýzy by měly být nezávislé na použitých technologiích. Jedná se tedy o návrh z pohledu analytika, rozpad dopadů na integraci s okolím a definování základních entit pro splnění požadavků. 

## Třívrstvá a modulární architektura
Aplikace bude rozdělena dle třívrstvé architektury. **Prezentační vrstva**, která bude obsahovat webové projekty potřebné pro splnění požadavků. Webová aplikace bude zastupovat Web pro uživatele. Business vrstva bude obsahovat aplikační logiku a databázová vrstva bude zajišťovat přístup k datům. Abychom splnili požadavek na snadnou rozšiřitelnost, identifikujeme hlavní rozdělení entit a tyto entity pak přiřadíme do jednotlivých modulů. Pro tento projekt je rozdělení následující: první skupinou jsou objekty vztahující se k produktu. Typicky obrázky produktu, přiřazení do kategorií a ostatní. Všechny tyto objekty přiřadíme do modulu „Catalog“. Jelikož k uživatelům chceme evidovat ještě další vlastnosti, potřebujeme také modul „UserProfile“, ve kterém tyto dotatečné informace k uživateli budeme evidovat. Posledním modulem jsou „Configuration“, ve kterém jsou uloženy všechny potřebné konfigurace, ke splnění požadavků zadavatele. 

# Návrh
Ve fázi designu se přebírají návrhy z předchozí fáze a doplňují se konkrétní parametry pro zvolené technologie (datové typy, typy objektů, návrhové vzory … atd.). Jedná se tedy o návrh z pohledu Software Architect (SA). 
## Definované technologie
* AspNet Core MVC 1.0.0 
* MSSQL Server
* IIS
* ADO.NEt
* MS Entity framework

## Alza.Core.Identity
Projekt obsahuje přepsané nebo upravené vlastnosti původní knihovny AspNet.Core.Identity. Níže jsou uvedeny základní entity, které jsou v projektu. Tento projekt řeší nedostatky původní knihovny, kdy pro volání databázových objektů je použit EntityFramework namísto Stored Procedures. Požadavky vyžadují Stored Procedures a to řeší tato knihovna. 

## Pernicek.Module
Jedním z požadavků je snadná rozšiřitelnost a z toho důvodu byla zvolena modulární architektura. Ta je v těchto případech realizována stejně jako to dělá Microsoft se svými knihovnami. Jsou zde využity prvky jako MiddlewareExtension a ServiceExtension. Tyto soubory se pak postarají o to, že v defaultním souboru Startup.cs v jakémkoliv webovém projektu je možné, po nareferencování knihoven, jednotlivé moduly jednoduše nalinkovat. 

Každý nový modul má definovanou strukturu složek, která nám pomůže logicky rozdělit jednotlivé části modulů. Primární složky, které se starají o zapouzdření každého z modulů jsou Configuration a Extensions. Složka Configuration obsahuje objekt, zastřešující vstupní proměnné do modulu. Typicky se přes tuto konfiguraci předává „connection string“ do databáze. Složka Extensions obsahuje objekty zajišťující „nainjectování“ jednotlivých implementací pro IOC kontejner a použití jednotlivých „middlewares“ pro potřeby modulu. Další složky pak vyjadřují horizontální rozdělení modulu do vrstev. První vrstvou je databáze a je reprezentována složkou Sql, která obsahuje veškeré potřebné SQL skripty pro daný modul. Vyšší vrstva v horizontálním rozdělení je Dal vrstva. Tato složka pak obsahuje všechny C# reprezentace databázových objektů neboli Entit. Tyto entity jsou POCO objekty, které nemají implementovánu žádnou logiku. Tyto objekty by tedy měly být co nejjednodušší a měly by přesně kopírovat navržené databázové tabulky/entity. Další složka obsahuje repozitáře, které pro tyto objekty zajišťují logiku načítání, ukládání, mazání a aktualizování. Dal vrstva je implementována záměrně přes interface jednotlivých repositářů, a to z toho důvodu, že je velice jednoduché následně vytvořit novou implementaci, která například bude používat EntityFramework či jiný ORM mapper. Stačí pak změnit jen cestu k dané implementaci v souboru ServiceExtension.cs a celý modul bude najednou používat zcela jiný přístup k datům, bez nutnosti změny jiných částí kódu. V Business adresáři je pak uvedena služba, zapouzdřující všechny UC (Use-case) pro daný modul. Právě přes tuto třídu bude s modulem komunikovat zbytek aplikace, neboli právě tato služba bude reprezentovat Facade pattern pro daný modul.

### User
Tento modul rozšiřuje ukládané informace o uživateli. Oproti modulu Alza.Core.Identity, který sdružuje přihlašovací údaje o uživateli, jeho role a claimy, tento modul ukládá dodatečné informace, které standardně neřeší AspNet Core Identity. Mezi tyto informace patří například datum narození, přezdívka či uživatelský obsah. Vazba mezi informacemi uloženými v Alza.Core.Identity a Pernicek.Module.User jsou realizovány stejnými ID pro objekty AspNetUsers a User. 

# Implementace
DOPLNIT
Ve fázi designu se přebírají návrhy z předchozí fáze a doplňují se konkrétní parametry pro zvolené technologie (datové typy, typy objektů, návrhové vzory … atd.). Jedná se tedy o návrh z pohledu Software Architect (SA). 
## Definované technologie
* AspNet Core MVC 1.0.0 
* MSSQL Server
* Entity Framework
## Alza.Core.Identity
Projekt obsahuje přepsané nebo upravené vlastnosti původní knihovny AspNet.Core.Identity. Níže jsou uvedeny základní entity, které jsou v projektu. Tento projekt řeší nedostatky původní knihovny, kdy pro volání databázových objektů je použit EntityFramework namísto Stored Procedures. Požadavky vyžadují Stored Procedures a to řeší tato knihovna. 

## Pernicek.Module
Jedním z požadavků je snadná rozšiřitelnost a z toho důvodu byla zvolena modulární architektura. Ta je v těchto případech realizována stejně jako to dělá Microsoft se svými knihovnami. Jsou zde využity prvky jako MiddlewareExtension a ServiceExtension. Tyto soubory se pak postarají o to, že v defaultním souboru Startup.cs v jakémkoliv webovém projektu je možné, po nareferencování knihoven, jednotlivé moduly jednoduše nalinkovat.


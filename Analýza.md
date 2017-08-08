Ve fázi analýzy se převádí business požadavky od zadavatele do ucelené formy v podobě UML diagramů. Objekty/Entity vytvořené ve fázi analýzy by měly být nezávislé na použitých technologiích. Jedná se tedy o návrh z pohledu analytika, rozpad dopadů na integraci s okolím a definování základních entit pro splnění požadavků. 

## Třívrstvá a modulární architektura
Aplikace bude rozdělena dle třívrstvé architektury. **Prezentační vrstva**, která bude obsahovat webové projekty potřebné pro splnění požadavků. Webová aplikace bude zastupovat Web pro uživatele.

**Business** vrstva bude obsahovat aplikační logiku a databázová vrstva bude zajišťovat přístup k datům. Abychom splnili požadavek na snadnou rozšiřitelnost, identifikujeme hlavní rozdělení entit a tyto entity pak přiřadíme do jednotlivých modulů.

Pro tento projekt je rozdělení následující: první skupinou jsou objekty vztahující se k produktu. Typicky obrázky produktu, přiřazení do kategorií a ostatní. Všechny tyto objekty přiřadíme do modulu „Catalog“. Jelikož k uživatelům chceme evidovat ještě další vlastnosti, potřebujeme také modul „UserProfile“, ve kterém tyto dotatečné informace k uživateli budeme evidovat. Posledním modulem jsou „Configuration“, ve kterém jsou uloženy všechny potřebné konfigurace, ke splnění požadavků zadavatele. 
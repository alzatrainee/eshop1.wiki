# Objednávky

Do dočasného modelu přenášíme data z uživatele, kterého najdeme z `AspNetUser` pres `Id`. Dále si z `AspNetUse`r také ukládáme `Countries`.

Hledáme, zda-li uživatel už v minulosti provedl objednávku - pokud ano, tak objednávku použijeme pro nalezení adresy a z ní zemi. Informace se následně uloží do modelu.

Pokud ne, nejdříve ověříme, zda-li byla adresa vyplněna při registraci. Pak děláme podobnou proceduru jako tahání informací z minulosti.

Pokud ani to, změní se button z `Edit` na `Add` a uživatel vyplní adresu.
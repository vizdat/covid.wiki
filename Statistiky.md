Autor: Pavel Brož

Aktualizované grafy v závěru článku [https://www.osel.cz/11114-co-nam-mohou-prozradit-koronavirove-statistiky.html](https://www.osel.cz/11114-co-nam-mohou-prozradit-koronavirove-statistiky.html) : 

spreadsheet ve formátu .ods:
[https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.ods](https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.ods)

spreadsheet ve formátu .xlsx:
[https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.xlsx](https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.xlsx)

Týdenní koeficient celkového počtu infikovaných je definovaný jako aktuální hodnota celkového (tj. kumulativního) počtu infikovaných děleno touto hodnotou o sedm dní zpět. Význam této hodnoty je analogický "rychlostnímu stupni" šíření nákazy - pokud tato hodnota zůstává v nějakém období zhruba konstantní a větší než 1, potom v tomto období probíhá zhruba exponenciální růst celkového počtu infikovaných. Pokud tato hodnota roste, pak je růst celkového počtu infikovaných dokonce ještě rychlejší než exponenciální, pokud klesá, pak je pomalejší, než exponenciální:
![](https://github.com/vizdat/covid/blob/master/01_Aktualizace_grafu_tydenni_koeficient_celkoveho_poctu_infikovanych.png)

Týdenní koeficient celkového počtu obětí je definován jako aktuální hodnota celkového (tj. kumulativního) počtu obětí děleno touto hodnotou o sedm dní zpět. Jeho význam je analogický významu týdenního koeficientu celkového počtu infikovaných, nyní ale pro celkový počet obětí:
![](https://github.com/vizdat/covid/blob/master/02_Aktualizace_grafu_tydenni_koeficient_celkoveho_poctu_obeti.png)

![](https://github.com/vizdat/covid/blob/master/03_Aktualizace_grafu_poctu_obeti_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/04_Aktualizace_grafu_poctu_obeti_na_milion_obyvatel_meritko_mimo_NY.png)

![](https://github.com/vizdat/covid/blob/master/05_Aktualizace_grafu_poctu_infikovanych_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/06_Aktualizace_grafu_poctu_infikovanych_na_milion_obyvatel_meritko_mimo_NY.png)

Na grafu počtu vyléčených je vidět, že ne všechny země aktualizují tento údaj pravidelně (viz např. skokové aktualizace u Norska), a některé země tento údaj přestaly aktualizovat až po dlouhé době (Španělsko). Některé země tento údaj neposkytují vůbec, anebo je zavádějící - např. Velká Británie uvádí počty vyléčených pouze pro území typu Gibraltar atd., ale ne pro vlastní Británii,  jiné ho zpětně anulovaly (Švédsko, které ale i před anulováním aktualizovalo počet vyléčených velice zřídka) - proto tyto země v tomto grafu nefigurují. Státy USA tento údaj neposkytují jednotlivě, ale USA jako celek uvádí sumární údaj. Protože počet aktivních případů se počítá jako počet infikovaných minus počet obětí minus počet vyléčených, je nutné relevanci aktivních případů porovnávat s tím, jestli daná země pravidelně aktualizuje počet vyléčených - pokud ne, tak potom je počet aktivních případů relevantní pouze ke dnům, ve kterých došlo k aktualizaci počtu vyléčených pro danou zemi:
![](https://github.com/vizdat/covid/blob/master/07_Aktualizace_grafu_poctu_vylecenych_na_milion_obyvatel.png)

Počet aktivních případů se počítá jako počet infikovaných minus počet obětí minus počet vyléčených, je tedy nutné jeho relevanci porovnávat s tím, jestli daná země pravidelně aktualizuje počet vyléčených - pokud ne, tak potom je počet aktivních případů relevantní pouze ke dnům, ve kterých došlo k aktualizaci počtu vyléčených pro danou zemi, zatímco v ostatních dnech vychází nadhodnocený (protože v těchto dnech se odečítá menší hodnota počtu vyléčených, než jaká by byla, pokud by se počet vyléčených pravidelně aktualizoval): 
![](https://github.com/vizdat/covid/blob/master/08_Aktualizace_grafu_poctu_aktivnich_pripadu_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/09_Aktualizace_grafu_poctu_aktivnich_pripadu_na_milion_obyvatel_mimo_USA.png)

![](https://github.com/vizdat/covid/blob/master/10_celosvetove_pocet_infikovanych_a_aktivnich_pripadu.png)

![](https://github.com/vizdat/covid/blob/master/11_celosvetove_pocet_obeti.png)

![](https://github.com/vizdat/covid/blob/master/12_Jizni_Korea_pocet_infikovanych_a_aktivnich_pripadu.png)

![](https://github.com/vizdat/covid/blob/master/13_Jizni_Korea_pocet_obeti.png)

![](https://github.com/vizdat/covid/blob/master/14_Ceska_Republika_pocet_infikovanych_a_aktivnich_pripadu.png)

![](https://github.com/vizdat/covid/blob/master/15_Ceska_Republika_pocet_obeti.png)


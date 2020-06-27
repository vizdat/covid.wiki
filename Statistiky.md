Autor: Pavel Brož

Aktualizované grafy v závěru článku [https://www.osel.cz/11114-co-nam-mohou-prozradit-koronavirove-statistiky.html](https://www.osel.cz/11114-co-nam-mohou-prozradit-koronavirove-statistiky.html) : 

spreadsheet ve formátu .ods:
[https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD_v2.ods](https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD_v2.ods)

spreadsheet ve formátu .xlsx:
[https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD_v2.xlsx](https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD_v2.xlsx)

(původní už neaktualizované verze spreadsheetů:
[https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.ods](https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.ods)
[https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.xlsx](https://github.com/vizdat/covid/blob/master/Coronavirov%C3%A1_epidemie-srovn%C3%A1n%C3%AD_zem%C3%AD.xlsx)
)

Týdenní koeficient celkového počtu infikovaných je definovaný jako aktuální hodnota celkového (tj. kumulativního) počtu infikovaných děleno touto hodnotou o sedm dní zpět. Význam této hodnoty je analogický "rychlostnímu stupni" šíření nákazy - pokud tato hodnota zůstává v nějakém období zhruba konstantní a větší než 1, potom v tomto období probíhá zhruba exponenciální růst celkového počtu infikovaných. Pokud tato hodnota roste, pak je růst celkového počtu infikovaných dokonce ještě rychlejší než exponenciální, pokud klesá, pak je pomalejší, než exponenciální:

![](https://github.com/vizdat/covid/blob/master/01_iK_aa_sp_Aktualizace_grafu_tydenni_koeficient_celkoveho_poctu_infikovanych.png)


Týdenní koeficient celkového počtu obětí je definován jako aktuální hodnota celkového (tj. kumulativního) počtu obětí děleno touto hodnotou o sedm dní zpět. Jeho význam je analogický významu týdenního koeficientu celkového počtu infikovaných, nyní ale pro celkový počet obětí:

![](https://github.com/vizdat/covid/blob/master/02_oK_aa_sp_Aktualizace_grafu_tydenni_koeficient_celkoveho_poctu_obeti.png)


Grafy počtu obětí na milión obyvatel - výběr zemí:

![](https://github.com/vizdat/covid/blob/master/03_oM_aa_sp_Aktualizace_grafu_poctu_obeti_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/03_oM_ab_sp_Aktualizace_grafu_poctu_obeti_na_milion_obyvatel_omezene_meritko.png)

Grafy počtu obětí na milión obyvatel - země EU:

![](https://github.com/vizdat/covid/blob/master/03_oM_ba_EU_Aktualizace_grafu_poctu_obeti_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/03_oM_bb_EU_Aktualizace_grafu_poctu_obeti_na_milion_obyvatel_omezene_meritko.png)


Grafy počtu infikovaných na milión obyvatel - výběr zemí:

![](https://github.com/vizdat/covid/blob/master/05_iM_aa_sp_Aktualizace_grafu_poctu_infikovanych_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/05_iM_ab_sp_Aktualizace_grafu_poctu_infikovanych_na_milion_obyvatel_omezene_meritko.png)

Grafy počtu infikovaných na milión obyvatel - země EU:

![](https://github.com/vizdat/covid/blob/master/05_iM_ba_EU_Aktualizace_grafu_poctu_infikovanych_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/05_iM_bb_EU_Aktualizace_grafu_poctu_infikovanych_na_milion_obyvatel_omezene_meritko.png)


Co se týče počtu vyléčených, ne všechny země aktualizují tento údaj pravidelně (např. Norsko tento údaj aktualizovalo jen několikrát), některé jiné země tento údaj přestaly aktualizovat až po dlouhé době (Španělsko), další země tento údaj neposkytují vůbec, anebo je zavádějící - např. Velká Británie uvádí počty vyléčených pouze pro území typu Gibraltar atd., ale ne pro vlastní Británii,  ještě jiné ho zpětně anulovaly (Švédsko, které ale i před anulováním aktualizovalo počet vyléčených velice zřídka) - proto tyto země v tomto grafu nefigurují. Státy USA tento údaj neposkytují jednotlivě, ale USA jako celek uvádí sumární údaj. V grafu jsou uvedeny jen země, které tento údaj aktualizují celkem pravidelně.
Graf počtu vyléčených na milión obyvatel - výběr zemí:

![](https://github.com/vizdat/covid/blob/master/07_vM_aa_sp_Aktualizace_grafu_poctu_vylecenych_na_milion_obyvatel.png)

Grafy počtu vyléčených na milión obyvatel - země EU:

![](https://github.com/vizdat/covid/blob/master/07_vM_ba_EU_Aktualizace_grafu_poctu_vylecenych_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/07_vM_bb_EU_Aktualizace_grafu_poctu_vylecenych_na_milion_obyvatel_omezene_meritko.png)


Počet aktivních případů se počítá jako počet infikovaných minus počet obětí minus počet vyléčených, je tedy nutné jeho relevanci porovnávat s tím, jestli daná země pravidelně aktualizuje počet vyléčených - pokud ne, tak potom je počet aktivních případů relevantní pouze ke dnům, ve kterých došlo k aktualizaci počtu vyléčených pro danou zemi (viz graf počtu vyléčených), zatímco v ostatních dnech vychází nadhodnocený (protože v těchto dnech se odečítá menší hodnota počtu vyléčených, než jaká by byla, pokud by se počet vyléčených pravidelně aktualizoval).
Graf počtu aktivních případů na milión obyvatel - výběr zemí:

![](https://github.com/vizdat/covid/blob/master/08_aM_aa_sp_Aktualizace_grafu_poctu_aktivnich_pripadu_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/08_aM_ab_sp_Aktualizace_grafu_poctu_aktivnich_pripadu_na_milion_obyvatel_omezene_meritko.png)

Grafy počtu aktivních případů na milión obyvatel - země EU:

![](https://github.com/vizdat/covid/blob/master/08_aM_ba_EU_Aktualizace_grafu_poctu_aktivnich_pripadu_na_milion_obyvatel.png)

![](https://github.com/vizdat/covid/blob/master/08_aM_bb_EU_Aktualizace_grafu_poctu_aktivnich_pripadu_na_milion_obyvatel_omezene_meritko.png)


Grafy celkového počtu infikovaných a obětí celosvětově:

![](https://github.com/vizdat/covid/blob/master/10_spc_aa_celosvetove_pocet_infikovanych_a_aktivnich_pripadu.png)

![](https://github.com/vizdat/covid/blob/master/10_spc_ab_celosvetove_pocet_obeti.png)


Grafy celkového počtu infikovaných a obětí Jižní Korea:

![](https://github.com/vizdat/covid/blob/master/10_spc_ba_Jizni_Korea_pocet_infikovanych_a_aktivnich_pripadu.png)

![](https://github.com/vizdat/covid/blob/master/10_spc_bb_Jizni_Korea_pocet_obeti.png)


Grafy celkového počtu infikovaných a obětí Česká Republika:

![](https://github.com/vizdat/covid/blob/master/10_spc_ca_Ceska_Republika_pocet_infikovanych_a_aktivnich_pripadu.png)

![](https://github.com/vizdat/covid/blob/master/10_spc_cb_Ceska_Republika_pocet_obeti.png)

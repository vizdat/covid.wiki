Jelikož jsou přiložené spreadsheety velice rozsáhlé, je záhodno při širších aktualizacích následovat postup, který eliminuje možnost "zaseknutí" spreadsheetu - to se týká zejména editace v Libre Office, který je přece jen významně pomalejší, než MS Excel (to píšu coby mnohaletý uživatel obou programů a přesto, že fandím Libre Office coby svobodnému softwaru).

Takže pokud chcete provést rozsáhlejší aktualizaci např. vložením kompletních dat na listy "inf", "iUS", "ob", "oUS" a "vyl" (zdrojová data jsou referována v záhlaví těchto listů), pak je vhodné postupně:

- vypnout automatický výpočet (menu Data - Spočítat - Automatický výpočet)
- provést aktualizaci na příslušných listech (Vložit jinak - Neformátovaný text, jako oddělovače zvolit tabelátor a čárku)
- zapnout automatický výpočet (menu Data - Spočítat - Automatický výpočet)
- pokud se některé hodnoty hned nezaktualizují, zkuste stisknout F9 (nebo menu Data - Spočítat - Přepočítat)
- grafy se často nezaktualizují hned, doporučuji uložit a zavřít soubor a otevřít znovu

Pokud některý z kroků výše opomenete, můžete být nemile překvapeni výsledkem - tak např. pokud zapomenete udělat první krok, spreadsheet s velkou pravděpodobností "vytuhne" (můžete čekat dlouhou dobu až dokončí výpočet, já to vzdal po více než hodině, kdy jsem zrušil proces a začal znovu). Pokud zapomenete udělat třetí krok, tj. znovu zapnout automatický výpočet, tabulky budou pokračovat po aktuálním datu hodnotou 31.12. a většina grafů bude obsahovat nulové přímky (tento stav je napravitelný zapnutím automatického výpočtu, uložením souboru, jeho zavřením a opětovným otevřením).

Pokud spreadsheety editujete v Libre Office, nepřejmenovávejte listy - Libre Office má tu nepříjemnou "vlastnost", že v tomto případě u většiny změnou dotčených grafů nahradí živý link mezi grafy a daty statickým seznamem hodnot (tzv. tabulkou dat), a z grafu se víceméně stane statický obrázek, další aktualizace dat ho už neovlivní. Tato změna je nevratná, buď můžete velice pracně redefinovat všechny řady ve všech dotčených grafech (velmi pracné, nedoporučuji), anebo se vrátit k záloze a začít znovu (mnohem rychlejší). Přejmenování listů není problém v MS Excel, grafy i poté referují na živá data.

List "dyn" umožňuje vybrat z popup menu libovolnou zemi a zobrazit pro ni příslušná data. Zatímco čísla se zaktualizují po změně výběru vždy, grafy jsou línější, někdy se zaktualizují hned, jindy vůbec - pokud nastane tento případ, doporučuji nejprve příslušný graf aktivovat poklepáním, takže se zvýrazní drobnými čtverečky jeho rohy, a poté teprve provést výběr z popup menu (bohužel lze takto aktivovat v daný moment jen jeden graf). Po deaktivaci grafu se kolikrát opět vrátí k neaktuálním hodnotám, jaké tam byly po otevření celého sešitu - tento problém opět nastává u Libre Office Calcu, u MS Excel jsem na něj ještě nenarazil (opět zdůrazňuji, že jinak fandím Libre Office).

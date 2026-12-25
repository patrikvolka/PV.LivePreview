# Živý náhled (PV.LivePreview) – příručka pro administrátora

[English](GUIDE.md) · **Čeština**

**Živý náhled** ukazuje při úpravě stránky, článku nebo jiné položky obsahu, jak bude vypadat na webu, a to ještě
před uložením. Náhled se sám obnoví chvíli po každé změně ve formuláři. Můžete přepínat mezi mobilem, tabletem,
laptopem a velkým monitorem.

Náhled **nic neukládá ani nepublikuje**. Změny se na web dostanou až po běžném uložení a publikování.

Instalace a technické podrobnosti pro vývojáře jsou v [README.cs.md](README.cs.md).

---

## 1. Zapnutí modulu

1. Otevřete **Nástroje → Funkce** (**Konfigurace → Funkce**, pokud web používá starší podobu menu).
2. Vyhledejte **PV Live Preview** a klikněte na **Zapnout**.

Po zapnutí je náhled u všech typů obsahu **vypnutý**. Zapnete ho pro typy, u kterých ho chcete (kapitola 2).

## 2. Zapnutí náhledu pro typy obsahu

### Více typů najednou (doporučeno)

1. Otevřete **Vzhled → Definice obsahu → Živý náhled**.
2. Zaškrtněte typy obsahu, u kterých chcete náhled (například Stránka, Článek blogu, Projekt). Tlačítkem
   **Vybrat vše** vyberete všechny.
3. V poli **Pozice pro vybrané typy obsahu** zvolte **Vpravo**, **Vlevo**, **Dole** nebo **Vypnuto**.
4. Klikněte na **Použít na vybrané**.

Tabulka ukazuje u každého typu jeho aktuální pozici. Odkazem **Upravit typ** otevřete podrobné nastavení.

> Náhled má smysl jen u typů, které mají na webu vlastní stránku nebo se zobrazují ve výpisu. U widgetů, menu
> a podobných typů ho nechte vypnutý.

### Podrobné nastavení jednoho typu

Otevřete **Vzhled → Definice obsahu → Typy obsahu**, u typu klikněte na **Upravit** a najděte sekci živého náhledu:

| Pole | Co zadat |
| --- | --- |
| **Pozice živého náhledu** | *Vypnuto*, *Vlevo*, *Vpravo* nebo *Dole*. Vpravo je nejpohodlnější na širokém monitoru. |
| **Zařízení zobrazená v toolbaru** | Která zařízení se v panelu nabízejí (Fluid, mobil, tablet, laptop, desktop, vlastní rozměr). Aspoň jedno zařízení musí zůstat, vestavěné nebo vlastní. |
| **Vlastní zařízení** | Vlastní zařízení, jedno na řádek ve tvaru `Název; šířka x výška`, například `Galaxy S20; 412x915`. Nejvýš 10, rozměry 200–3840 px. |
| **Výchozí zařízení** | Zařízení, které se zobrazí, dokud si uživatel sám nevybere jiné. Výchozí je laptop. |
| **Zpoždění aktualizace (ms)** | Jak dlouho po poslední změně počkat s obnovením náhledu (100–5000, výchozí 600 = 0,6 s). U náročných stránek zvyšte. |
| **Při otevření editace skrytý** | Náhled se vykreslí, až ho uživatel zobrazí. Pro typy, jejichž stránka se vykresluje pomalu. |

Typ obsahu uložte.

## 3. Práce s náhledem při úpravě obsahu

Otevřete položku obsahu k úpravě. Vedle formuláře (nebo pod ním) se zobrazí panel náhledu. Nahoře je lišta
s tlačítky:

| Ovládání | K čemu je |
| --- | --- |
| **Zařízení** (ikony) | Přepnutí mezi Fluid (přes celý panel), mobilem, tabletem, laptopem, desktopem a vlastními zařízeními. |
| **Vlastní rozměr** | Zadáte šířku a výšku zařízení, které chcete vyzkoušet. |
| **Otočit** | Mobil a tablet na výšku / na šířku. U vlastního rozměru prohodí šířku a výšku. |
| **Měřítko** | Zařízení přizpůsobené panelu, nebo skutečná velikost (100 %) s posuvníky. |
| **Detail / Souhrn** | Stránka položky, nebo jak vypadá ve výpisu (například karta článku na blogu). |
| **Automatická aktualizace** | Vypnutím se náhled obnovuje jen tlačítkem **Obnovit náhled**. Hodí se při psaní dlouhých textů. Když jsou ve formuláři nezobrazené změny, tlačítko zežloutne. |
| **Posunout na změny** | Po každé aktualizaci se náhled posune k místu, které jste změnili, a krátce ho zvýrazní. |
| **Celá obrazovka** | Náhled přes celou obrazovku. Zpět klávesou Esc. |
| **Otevřít v samostatném okně** | Náhled ve vlastním okně, například na druhém monitoru. Formulář dostane celou šířku. Zavřením okna se náhled vrátí do panelu. |
| **Skrýt živý náhled** | Skryje panel. Zpět ho vrátíte tlačítkem **Zobrazit živý náhled** vpravo dole. |
| **Nápověda** | Popis všech funkcí přímo v administraci. |

U panelu vlevo nebo vpravo změníte šířku tažením jeho okraje, dvojklikem vrátíte výchozí. U panelu dole změníte výšku
tažením pravého dolního rohu. Pod lištou je informační řádek s časem
poslední aktualizace, rychlostí serveru a jazykem náhledu.

Prohlížeč si pamatuje vaše volby (zařízení, měřítko, skrytí panelu…), takže je nemusíte nastavovat znovu.

### Klávesové zkratky

| Zkratka | Akce |
| --- | --- |
| Alt+Shift+L | skrýt / zobrazit náhled |
| Alt+Shift+1 až 9 | přepnout zařízení (v pořadí tlačítek) |
| Alt+Shift+O | otočit zařízení |
| Alt+Shift+0 | měřítko: přizpůsobit / 100 % |
| Alt+Shift+D | Detail / Souhrn |
| Alt+Shift+Enter | celá obrazovka |
| Alt+Shift+R | obnovit náhled |
| Alt+Shift+W | samostatné okno / vrátit do panelu |
| Esc | ukončit celou obrazovku |

### Co v náhledu funguje jinak než na webu

- Odkazy se otevírají v nové záložce, aby náhled zůstal na místě.
- Formuláře (například kontaktní) v náhledu nejdou odeslat.
- Google Analytics a Google Tag Manager z Orchard Core se v náhledu nenačtou, takže se nezapočítá jako návštěva.
  Nezobrazí se ani lišta cookies modulu PV.GoogleConsent2Module.
- Vícejazyčný obsah se zobrazí v jazyce položky.

## 4. Kdo může náhled používat

| Oprávnění | Co umožňuje |
| --- | --- |
| **Use Live Preview when editing content** | Zobrazení náhledu v editoru. Ve výchozím stavu ho mají role **Administrator**, **Editor**, **Author** a **Contributor**. Uživatel musí zároveň smět danou položku upravovat. |
| **Edit Content Types** | Nastavení náhledu u typů obsahu a stránka **Živý náhled** v Definici obsahu. Běžně jen **Administrator**. |

Oprávnění upravíte v **Řízení přístupu → Role** (ve starší podobě menu **Zabezpečení → Role**). Pokud chcete některé roli náhled vypnout (například kvůli zátěži
serveru), odeberte jí první oprávnění.

## 5. Časté problémy

| Problém | Řešení |
| --- | --- |
| Náhled se v editoru vůbec nezobrazuje | Typ obsahu má pozici *Vypnuto* (kapitola 2), nebo vaše role nemá oprávnění **Use Live Preview when editing content**. Zkontrolujte také, že není skrytý: vpravo dole by bylo tlačítko **Zobrazit živý náhled**. |
| Nad náhledem je žlutý pruh s chybami | Obsah obsahuje chyby (například adresu stránky už používá jiná položka). Náhled se zobrazí, ale položku nepůjde uložit, dokud chyby neopravíte. |
| „Vaše přihlášení vypršelo“ | Obnovte stránku a přihlaste se znovu. Rozepsané změny si před obnovením zkopírujte. |
| „Nemáte oprávnění zobrazit náhled tohoto obsahu“ | Vaše role nesmí tuto položku upravovat, nebo nemá oprávnění k náhledu. |
| Samostatné okno se neotevře | Prohlížeč zablokoval vyskakovací okno. Povolte pro tento web vyskakovací okna. |
| Náhled se obnovuje pomalu nebo zatěžuje server | U typu zvyšte **Zpoždění aktualizace**, zapněte **Při otevření editace skrytý**, nebo při psaní vypněte **Automatickou aktualizaci**. |
| Náhled vypadá jinak než web po uložení | Zkontrolujte, zda jste položku po uložení i publikovali. Pokud rozdíl trvá, pošlete vývojáři adresu stránky a popis rozdílu. |

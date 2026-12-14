# 📘 Opis projektu / Project description

🇵🇱 **PL**

To jest wstępna wersja płytki PCB przeznaczonej dla modułu radiowego **HT-RA62** połączonego z płytką nrf52840.

Płytka została zaprojektowana z myślą o oprogramowaniu **FakeTec** – działa na niej **Meshtastic** oraz **Meshcore**.

> ⚠️ **Status projektu i ważne uwagi:**
> * **Wstępne testy:** Płytka została już wstępnie przetestowana – po wlutowaniu nRF52840 i wpięciu modułu HT-RA62 układ uruchamia się poprawnie. Zewnętrzne wyjścia nie były jeszcze dokładnie testowane.
> * **Układ BMS nie działa:** W obecnej rewizji płytki układ BMS jest źle połączony – **należy używać wyłącznie trybu DIRECT** (zworka **JP3**). Zostanie to poprawione w kolejnej wersji.
> * **Aktualizacja wkrótce:** Strona i pliki projektu będą wkrótce aktualizowane w związku z nadchodzącą wersją **v3** v2 posiada miejsce na filtr SAW ale będzie skip na wersję v3 z sprawnym bms na płytce.

W repozytorium znajduje się folder `gerber_to_order` z kompletnymi plikami produkcyjnymi, które można bezpośrednio wysłać do **JLCPCB**, aby wykonać własne prototypy i samodzielnie przetestować działanie płytki.

### Bootloader (nRF52840)

W folderze `Bootloader OTA` znajdziesz **dwie wersje bootloadera** do wyboru:
* **Oryginalna wersja (OTAFIX):** [Adafruit_nRF52_Bootloader_OTAFIX](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX)
* **Nowsza, częściej aktualizowana wersja od Meshtastic:** [Meshtastic nRF52_Bootloader](https://github.com/meshtastic/nRF52_Bootloader)

Bootloader pozwala na aktualizację oprogramowania przez **Bluetooth (OTA)** za pomocą aplikacji **DFU** (pakiet [`no.nordicsemi.android.dfu`](https://play.google.com/store/apps/details?id=no.nordicsemi.android.dfu)), dostępnej w sklepie Google Play.

> **Automatyczne aktualizacje:** Ustawiłem skrypt, który codziennie sprawdza oba repozytoria i w razie pojawienia się nowej wersji automatycznie aktualizuje pliki w folderze `Bootloader OTA`.

Wybór bootloadera należy już do Ciebie – osobiście wybieram ten od **Meshtastic**, ponieważ ciągle wprowadzane są do niego poprawki.

---

## ⚙️ Instrukcja montażu (PL)

| Punkt / złącze | Opis |
|----------------|------|
| **BT_C3** | Jeśli chcesz używać anteny Bluetooth, **połącz punkt BT_C3 z kondensatorem C3 znajdującym się na górze płytki ProMicro NRF52840**. |
| **J2** | **Musisz zlutować (zrobić zworkę)** w tym miejscu, jeśli **nie** wlutujesz tam kabelków od przycisku. Jest to **miejsce odcinania zasilania od pakietu baterii do płytki PCB**. |
| **BAT2** | W złącze **BAT2** wpinasz **pakiet baterii / zasilanie**. |
| **JP3** | Punkt na dole płytki PCB. Zlutuj odpowiednią zworkę: <br>• **DIRECT** – **bezpośrednie połączenie z bateriami bez układu BMS (WYMAGANE – używaj tylko tego trybu!)** <br>• **BMS** – ⚠️ *nieużywane w tej wersji (układ BMS nie działa, zostanie poprawiony w nowszej rewizji)* |
| **Zewnętrzne wyjście THT (moduł HT-RA62)** | Aby zewnętrzne wyjście lutowane THT działało prawidłowo, **należy wykonać zworkę bezpośrednio na module HT-RA62** (zgodnie z dokumentacją modułu – zobacz zdjęcie poniżej). |
| **CHARGEBOOST (ProMicro nrf52840)** | ⚠️ **Nie zapomnij zlutować zworki CHARGEBOOST na płytce ProMicro**, bo dosięgnie cię *klątwa super-wolnego ładowania baterii*! |

**Zworka na module HT-RA62 (dla wyjścia THT domyślnie moduł działa na złączu obok):**  
![](PHOTOS/ht_ra62_zworka.png)

---

🇬🇧 **ENG**

This is an early version of a PCB designed for the **HT-RA62** radio module paired with an nrf52840 board.

The board is intended to be used with **FakeTec-based firmware** – it supports **Meshtastic** and **Meshcore**.

> ⚠️ **Project status & important notes:**
> * **Preliminary testing:** The board has been preliminarily tested – after mounting the nRF52840 and connecting the HT-RA62 module, the board powers up and runs properly. External outputs have not been tested yet.
> * **Onboard BMS does not work:** In the current PCB revision, the BMS circuit is non-functional – **you must use DIRECT mode only** (**JP3** jumper). This will be fixed in a newer version.
> * **Update coming soon:** This page and repository will be updated soon as **version v3** is on the way.

The repository includes the `gerber_to_order` folder with complete manufacturing files that can be sent directly to **JLCPCB** to produce your own prototypes and test the board yourself.

### Bootloader (nRF52840)

In the `Bootloader OTA` folder, you will find **two bootloader versions** to choose from:
* **Original version (OTAFIX):** [Adafruit_nRF52_Bootloader_OTAFIX](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX)
* **Newer, more frequently updated version from Meshtastic:** [Meshtastic nRF52_Bootloader](https://github.com/meshtastic/nRF52_Bootloader)

This bootloader allows you to perform firmware updates over **Bluetooth (OTA)** using the **DFU** app (package [`no.nordicsemi.android.dfu`](https://play.google.com/store/apps/details?id=no.nordicsemi.android.dfu)), available on the Google Play Store.

> **Auto-updates:** I set up a script that checks both repositories daily and automatically updates the files in the `Bootloader OTA` folder whenever a new version is released.

Which bootloader you use is up to you – personally, I choose the **Meshtastic** one because fixes and improvements are continuously being added.

---

## ⚙️ Assembly instructions (ENG)

| Point / connector | Description |
|-------------------|-------------|
| **BT_C3** | If you want to use the Bluetooth antenna, **connect the BT_C3 point to the capacitor C3 located on the top side of the ProMicro NRF52840 board**. |
| **J2** | You **must solder a jumper** here if you do **not** solder wires from the push button. This is the **power cut-off point from the battery pack to the PCB**. |
| **BAT2** | Plug the **battery pack / power supply** into the **BAT2** connector. |
| **JP3** | Point at the bottom of the PCB. Solder the jumper as follows: <br>• **DIRECT** – **direct connection to the batteries without the BMS (REQUIRED – use this mode only!)** <br>• **BMS** – ⚠️ *do not use in this revision (onboard BMS does not work, will be fixed in a newer version)* |
| **External THT output (HT-RA62 module)** | For the external soldered THT output to work, **you need to bridge a jumper directly on the HT-RA62 module** (see photo below). |
| **CHARGEBOOST (ProMicro nrf52840)** | ⚠️ **Don’t forget to solder the CHARGEBOOST jumper on the ProMicro board**, otherwise you’ll be cursed with *super-slow battery charging*! |

**Jumper on the HT-RA62 module (for THT output):**  
![](PHOTOS/ht_ra62_zworka.png)

---

## 📦 BOM – Bill of Materials
| Element / Part                               | Opis / Description                      | Link                                       |
|----------------------------------------------|-----------------------------------------|--------------------------------------------|
| **Guzik 3x6x4.3mm / Button**                 | Tactile switch                          | https://s.click.aliexpress.com/e/_c45q3wJj |
| **Pro Micro NRF52840**                       | Moduł sterujący / controller module     | https://s.click.aliexpress.com/e/_c35eE1rf |
| **Rezystory 0805 / Resistors 0805**          | Standard SMD resistors                  | https://s.click.aliexpress.com/e/_c3W7grmd |
| **Kondensatory 0805 / Capacitors 0805**      | Standard SMD capacitors                 | https://s.click.aliexpress.com/e/_c32s48df |
| **BMS F312F‑G**                              | Battery management system *(nieużywany w tej rewizji / unused in this rev)* | https://s.click.aliexpress.com/e/_c4cIWJS9 |
| **MOSFET 8205A**                             | Dual MOSFET *(nieużywany w tej rewizji / unused in this rev)* | https://s.click.aliexpress.com/e/_c3kEg6Cz |
| **2xZŁĄCZE SMA(GÓRNE)BWSMA-KWE-Z001**        | 2xSMA CONNECTOR(UP)BWSMA-KWE-Z001       | https://s.click.aliexpress.com/e/_c3BdU6El |
| **Moduł Radiowy HT-RA62(868Mhz)**            | HT-RA62 LORA RADIO MODULE(868Mhz)       | https://s.click.aliexpress.com/e/_c3Z7NUnB |
| **(Opcjonalnie) OLED 0.96" SSD1306**         | Optional display                        | https://s.click.aliexpress.com/e/_c36V0BV3 |
| **(Opcjonalnie) GPS**                        | Optional GPS                            | https://s.click.aliexpress.com/e/_c3rXLNln |


![](PHOTOS/1.png)
![](PHOTOS/2.png)
![](PHOTOS/3.png)
![](PHOTOS/schematic.png)

## 💖 Pomóż mi tworzyć dalej 💖

Ten projekt powstał z **pasji i chęci pomocy innym** – może właśnie **Tobie**.  
Jeśli **pomogłem Ci w czymś ważnym**, możesz się odwdzięczyć symbolicznie:  
**☕ kawą, 🍺 piwkiem albo energetykiem ⚡ – wybór należy do Ciebie!**

### 🧠 Twoje wsparcie:

- **Pozwala rozwijać** ten i kolejne projekty 🚀  
- **Pokazuje, że to co robię, ma sens** ❤️  
- **Realnie wpływa** na to, co mogę dać innym.
- **Motywuje** mnie do działania i częstych aktualizacji 🔄  
- **Pomaga kolejnym osobom**, którym może się to przydać 🙌  
- **Dajesz mi znak, że to działa i warto** 👏

### **Metody Wsparcia:**
### ☕︎ **Wsparcie przez BuyMeCoffee:**

[![Kup mi kawę](https://img.shields.io/badge/Kup%20mi%20kawę-%E2%98%95%EF%B8%8F-orange?style=for-the-badge&logo=buy-me-a-coffee)](https://buymeacoffee.com/nekkogamma)

### 📲 **Wsparcie przez Revolut:**

1. **Nazwa użytkownika**: `@nekkogamma`  
2. **Bezpośredni link** do darowizny:  
   [Kliknij tutaj, aby wesprzeć](https://revolut.me/nekkogamma)

3. **Revolut QR** (skanowanie):  
<a href="https://revolut.me/nekkogamma" target="_blank">
  <img src="PHOTOS/darowizna.png" alt="Revolut QR" width="200"/>
</a>

🔗 **Alternatywnie**:  
[revolut.me/nekkogamma](https://revolut.me/nekkogamma)

BITCOIN:
bc1pzthhnzcesmg2g8sfc4gfm2c935h02s4rxknkyscjmmwejdffseesz32z3f

<img src="PHOTOS/memewsparcie.png" alt="funny support meme" width="400"/>

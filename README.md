# LubriCore

Downloads van **LubriCore**, de smeerapp voor de pc (Windows) en de telefoon (Android), gebouwd op de smeer-werkmap in Excel. Op deze pagina staan alleen de installatiebestanden; de broncode is niet openbaar.

**[Nieuwste versie downloaden](https://github.com/Gx2205/lubricore-releases/releases/latest)**: kies daar `LubriCore-Setup-<versie>.exe`.

*English below.*

## Nederlands

### Pc installeren

1. Download `LubriCore-Setup-<versie>.exe` bij de [nieuwste versie](https://github.com/Gx2205/lubricore-releases/releases/latest).
2. Start het bestand. Windows kan waarschuwen omdat het installatiebestand niet digitaal ondertekend is: klik dan op **Meer informatie** en daarna op **Toch uitvoeren**.
3. Kies voor wie en waar je installeert. Installeer je alleen voor jezelf, dan zijn er geen beheerdersrechten nodig.
4. Open LubriCore, klik rechtsboven op **Importeren**, kies de werkmap met **Bestand kiezen** en klik op **Import bevestigen**. Dat hoeft maar één keer.

Heb je al een oudere versie? Die hoef je niet eerst te verwijderen: de nieuwe versie komt eroverheen en je gegevens blijven.

### Telefoon installeren

De telefoon-app staat niet op deze pagina: je krijgt hem van de pc. Telefoon en pc moeten op hetzelfde netwerk zitten.

1. Zet op de pc in **Instellingen → Telefoons** de schakelaar **Telefoons mogen verbinden** aan en klik op **QR-code tonen**.
2. Scan de code met de camera van de telefoon. Er opent een pagina van de pc waar je de app downloadt en installeert. De pagina legt ook de gebruikelijke Android-meldingen uit.
3. Open LubriCore op de telefoon, tik op **Koppelen** en scan de code. Een code werkt 5 minuten en voor één telefoon; toon zo nodig een nieuwe.

### Updates

- **Pc:** LubriCore zoekt kort na het starten en daarna elke 6 uur op deze pagina naar een nieuwe versie en downloadt die op de achtergrond. Klik daarna op **Herstarten en bijwerken**, of op **Later**: dan installeert hij als je LubriCore sluit. Zelf zoeken kan via **Instellingen → Excel-bestand → App-updates → Nu controleren**.
- **Telefoon:** zodra de pc de nieuwe versie heeft, toont de telefoon na het synchroniseren **Update beschikbaar** op Home. Tik op **Update downloaden** en daarna op Installeren. Gegevens en koppeling blijven.
- **Wat er nieuw is** staat bij elke [versie](https://github.com/Gx2205/lubricore-releases/releases) en in de app onder **Instellingen → Excel-bestand → App-updates → Wat is er veranderd per versie**.

### Goed om te weten

- LubriCore werkt volledig offline, zonder account en zonder cloud. Internet is alleen nodig om updates van deze pagina te halen.
- Telefoon en pc praten alleen over het eigen netwerk, versleuteld, en alleen gekoppelde telefoons komen binnen. Een telefoon kwijt? Verwijder hem in **Instellingen → Telefoons**.
- Het Excel-bestand blijft de basis. De app past alleen de cellen aan die je wijzigt en maakt bij elke opslag een back-up.
- De handleiding staat in de app onder **Help**.

### Bestanden bij elke versie

| Bestand | Waarvoor |
|---|---|
| `LubriCore-Setup-<versie>.exe` | Het installatiebestand voor de pc. |
| `latest.yml`, `LubriCore-Setup-<versie>.exe.blockmap` | Gebruikt de app zelf voor updates; die hoef je niet te downloaden. |

Systeemeisen: Windows 10 of 11 (64-bit) en Android 7 of nieuwer.

## English

LubriCore is a lubrication app for the PC (Windows) and the phone (Android), built on the lubrication workbook in Excel. This page only holds the installers; the source code is not public. The app starts in Dutch; switch to English with **NL / EN** at the top.

### Install on a PC

1. Download `LubriCore-Setup-<version>.exe` from the [latest version](https://github.com/Gx2205/lubricore-releases/releases/latest).
2. Run it. Windows may warn because the installer is not digitally signed: click **More info**, then **Run anyway**.
3. Choose who to install for and where. Installing just for yourself needs no administrator rights.
4. Open LubriCore, click **Import** at the top right, pick the workbook with **Choose file** and click **Confirm import**. You only do this once.

Already have an older version? No need to remove it first: the new version installs over it and your data stays.

### Install on a phone

The phone app is not on this page: the phone gets it from the PC. Phone and PC must be on the same network.

1. On the PC, in **Settings → Phones**, switch on **Phones may connect** and click **Show QR code**.
2. Scan the code with the phone's camera. A page from the PC opens where you download and install the app. It also explains the usual Android warnings.
3. Open LubriCore on the phone, tap **Pair** and scan the code. A code works for 5 minutes and for one phone; show a new one if needed.

### Updates

- **PC:** LubriCore looks for a new version on this page shortly after it starts and then every 6 hours, and downloads it in the background. Then click **Restart to update**, or **Later**: it then installs when you close LubriCore. To look yourself: **Settings → Excel file → App updates → Check now**.
- **Phone:** once the PC has the new version, the phone shows **Update available** on Home after a sync. Tap **Download update**, then Install. Data and pairing stay.
- **What is new** is listed with each [version](https://github.com/Gx2205/lubricore-releases/releases) and in the app under **Settings → Excel file → App updates → What changed in each version**.

### Good to know

- LubriCore works fully offline, with no account and no cloud. The internet is only used to get updates from this page.
- Phone and PC only talk over your own network, encrypted, and only paired phones get in. Lost a phone? Remove it in **Settings → Phones**.
- The Excel file stays the master. The app only changes the cells you edit and makes a backup with every save.
- The manual is in the app under **Help**.

### Files in each version

| File | What it is for |
|---|---|
| `LubriCore-Setup-<version>.exe` | The installer for the PC. |
| `latest.yml`, `LubriCore-Setup-<version>.exe.blockmap` | Used by the app itself for updates; you don't need to download them. |

Requirements: Windows 10 or 11 (64-bit) and Android 7 or newer.

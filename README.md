# GeoGokker

**[Nederlands](#nederlands) · [English](#english)**

---

## Nederlands

Raad waar ter wereld je bent aan de hand van Street View — een spel voor het hele huishouden, als zelfstandige Android-app. Alles draait op de telefoon; met meerdere telefoons op hetzelfde Wi-Fi speel je samen een party.

### Download

**[⬇ GeoGokker.apk downloaden](https://github.com/GosseVledder/GeoGokker/releases/latest/download/GeoGokker.apk)** · alle versies: [Releases](https://github.com/GosseVledder/GeoGokker/releases)

### Installeren

1. Open de link hierboven op je Android-telefoon (Android 7 of nieuwer).
2. Open het gedownloade bestand en sta *installeren uit onbekende bron* toe.
3. Eerste start: de app zet de locaties klaar (enkele seconden) en vraagt je naam. Taal kiezen kan rechtsboven (NL / EN).

### Updates

Vanaf versie 2.2.0 kijkt de app zelf één keer per dag of er een nieuwe versie is (ook via *Instellingen → Updates*). Tik dan op **Downloaden** en installeer het bestand over de oude app heen; je voortgang blijft bewaard. Heb je 2.1.0 of ouder? Installeer 2.2.0 dan één keer via de link hierboven.

### Street View instellen (eenmalig per telefoon)

De app bevat geen Google-sleutel; die scan je als QR-code. De app vraagt *Wie ben jij?*:

- **Ik ben de eerste in huis** — de beheerder toont de QR-code op de pc (`npm run key:qr` in de GeoGokker-map). Scannen, klaar. Plakken van de sleutel kan ook.
- **Iemand in huis speelt al** — op die telefoon: *Instellingen → Google-sleutel → Delen met een andere telefoon → Toon QR-code*, en scannen. De pc is niet nodig.

Zie je een testbeeld van Amsterdam, dan werkt het. Werkt de sleutel niet? De beheerder controleert in Google Cloud dat de sleutel de verwijzer `https://app.geogokker.invalid/*` toestaat en de **Maps Embed API** en **Street View Static API** mag gebruiken.

### Spelen

Alleen, met de **Dagelijkse uitdaging** (iedereen dezelfde vijf locaties), of samen in een **Party** via hetzelfde Wi-Fi. Alle uitleg staat in de app onder **?** rechtsboven.

---

## English

Guess where in the world you are from Street View — a game for the whole household, as a standalone Android app. Everything runs on the phone; with several phones on the same Wi-Fi you play a party together.

### Download

**[⬇ Download GeoGokker.apk](https://github.com/GosseVledder/GeoGokker/releases/latest/download/GeoGokker.apk)** · all versions: [Releases](https://github.com/GosseVledder/GeoGokker/releases)

### Install

1. Open the link above on your Android phone (Android 7 or newer).
2. Open the downloaded file and allow *install from unknown sources*.
3. First start: the app prepares the locations (a few seconds) and asks your name. Pick your language at the top right (NL / EN).

### Updates

From version 2.2.0 the app checks once a day for a new version (also via *Settings → Updates*). Tap **Download** and install the file over the old app; your progress is kept. On 2.1.0 or older? Install 2.2.0 once via the link above.

### Set up Street View (once per phone)

The app contains no Google key; you scan it as a QR code. The app asks *Who are you?*:

- **I'm the first one in the house** — the admin shows the QR code on the PC (`npm run key:qr` in the GeoGokker folder). Scan, done. Pasting the key works too.
- **Someone here already plays** — on that phone: *Settings → Google key → Share with another phone → Show QR code*, and scan. No PC needed.

See a test view of Amsterdam? Then it works. Key not working? The admin checks in Google Cloud that the key allows the referrer `https://app.geogokker.invalid/*` and may use the **Maps Embed API** and **Street View Static API**.

### Play

Solo, with the **Daily challenge** (everyone gets the same five locations), or together in a **Party** over the same Wi-Fi. All help is in the app under **?** at the top right.

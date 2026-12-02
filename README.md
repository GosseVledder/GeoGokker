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

De app bevat geen Google-sleutel. De app vraagt *Wie ben jij?*:

- **Ik ben de beheerder** — jij maakt één keer een Google-sleutel (± 10–20 minuten; op pc, tablet of telefoon). In de app staat een stappenplan met de tijd per stap: tik bij de eerste start op *📖 Stappenplan*, of later op **?** → *Street View-sleutel*. Kopieer daarna de sleutel en tik *Sleutel plakken → 📋 Plakken uit klembord*. Gemaakt op de pc? Kopieer hem dan met Google Lens van het scherm.
- **Iemand in huis speelt al** — op de telefoon van de beheerder: *Instellingen → Google-sleutel → Delen met een andere telefoon*, kies of jouw telefoon verder mag delen, *Toon QR-code*, en scannen. De pc is niet nodig.

Zie je een testbeeld van Amsterdam, dan werkt het. Werkt de sleutel niet? De beheerder controleert in Google Cloud dat de sleutel de verwijzer `https://app.geogokker.invalid/*` toestaat en de **Maps Embed API** en **Street View Static API** mag gebruiken.

### Kosten

GeoGokker is gratis: geen advertenties, geen aankopen, geen account. Spelers betalen niets.

De **beheerder** moet bij Google wel één keer een **betaalmethode** opgeven: Google eist een factureringsaccount, ook voor gratis onderdelen ([bron](https://developers.google.com/maps/documentation/embed/quickstart)). In Nederland kan dat met een creditcard of betaalpas (Visa, Mastercard, American Express) of met je bankrekening via automatische incasso; sommige passen met extra verificatie accepteert Google niet ([bron](https://docs.cloud.google.com/billing/docs/resources/currency)). De onderdelen die GeoGokker gebruikt zijn **gratis**: de Maps Embed API (de beelden, onbeperkt; [bron](https://developers.google.com/maps/documentation/embed/usage-and-billing)) en de Street View-metadata ([bron](https://developers.google.com/maps/documentation/streetview/metadata)). Bij normaal gebruik betaal je dus €0; het stappenplan in de app zet ook een budgetalarm. Street View via 4G/5G gaat wel van je databundel af.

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

The app contains no Google key. The app asks *Who are you?*:

- **I'm the admin** — you create a Google key once (about 10–20 minutes; on a PC, tablet or phone). The app has a step-by-step guide with the time per step: tap *📖 Step-by-step* at the first start, or later **?** → *Street View key*. Then copy the key and tap *Paste key → 📋 Paste from clipboard*. Created it on the PC? Copy it from the screen with Google Lens on your phone.
- **Someone here already plays** — on the admin's phone: *Settings → Google key → Share with another phone*, choose whether your phone may share it further, *Show QR code*, and scan. No PC needed.

See a test view of Amsterdam? Then it works. Key not working? The admin checks in Google Cloud that the key allows the referrer `https://app.geogokker.invalid/*` and may use the **Maps Embed API** and **Street View Static API**.

### Costs

GeoGokker is free: no ads, no purchases, no account. Players pay nothing.

The **admin** does have to add a **payment method** at Google once: Google requires a billing account, even for free services ([source](https://developers.google.com/maps/documentation/embed/quickstart)). In the Netherlands that can be a credit or debit card (Visa, Mastercard, American Express) or your bank account via direct debit; Google does not accept some cards that need extra verification ([source](https://docs.cloud.google.com/billing/docs/resources/currency)). The parts GeoGokker uses are **free**: the Maps Embed API (the imagery, unlimited; [source](https://developers.google.com/maps/documentation/embed/usage-and-billing)) and the Street View metadata ([source](https://developers.google.com/maps/documentation/streetview/metadata)). With normal use you pay €0; the in-app guide also sets up a budget alert. Street View over 4G/5G does use your mobile data.

### Play

Solo, with the **Daily challenge** (everyone gets the same five locations), or together in a **Party** over the same Wi-Fi. All help is in the app under **?** at the top right.

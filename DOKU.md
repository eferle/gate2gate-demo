# Gate2Gate — Dokumentation (Version 2, finale Version)

> Diese Doku beschreibt die **finale V2** der Gate2Gate-Demo: was die App ist, wie sie technisch funktioniert, welche Screens und Flows es gibt, welche Regeln gelten und wie die UI aufgebaut ist. Sie ist so geschrieben, dass sowohl ein Mensch sie versteht als auch eine KI (z. B. ChatGPT) präzise damit arbeiten kann.

## 0. Kurz-Orientierung für KI-Agenten

- Die App ist **eine einzige, statische HTML-Datei** (`index.html`, identisch mit `v2.html`) — kein Build, kein Framework, kein Backend.
- Alles läuft im Browser. Daten sind **Demo-Daten** im Code; Nutzerzustand liegt in `localStorage`.
- Einstiegspunkte im Code: `render()` (zentrale Render-Schleife), die Screen-Funktionen `mapScreen()`, `tripScreen()`, `discoverScreen()`, die Dialog-Funktion `dialogContent()`, der geführte Flow `guideView(compact)`, die Live-Navigation `cameraView()`, das Karten-Sheet `sheetBody()`, sowie die Navigations-Berechnung `navSteps()` / `destSteps()`.
- Interaktion läuft über **Event-Delegation**: ein `click`-Listener auf `document` liest `data-action` und verzweigt in einer großen `switch`-Anweisung (siehe Abschnitt 9).
- Es gibt **kein Login-Backend**: „Anmelden" ≠ echtes Konto, sondern nur ein lokales Profil; „Scannen" ist simuliert.

## 1. Produktidee

Gate2Gate ist ein **Reisebegleiter für den Flughafen-Umstieg**. Kern ist die Frage: „Wie komme ich entspannt und rechtzeitig von der Ankunft zum Anschluss-Gate — inklusive Barrierefreiheit, Zwischenstopps und optionalem Begleitroboter?"

Die App verbindet drei Dinge:
1. **Reise/Anschluss** (Flug, Gate, Boardingzeit),
2. **Person/Profil** (Mobilitätsbedürfnisse, Verifizierung per Ausweis),
3. **Weg/Navigation** (normale Navigation mit Wegbeschreibung und eine Live-Navigation).

Daraus entstehen personalisierte Vorteile: barrierefreier Weg, mehr Zeit, Roboter zum Gate, Zwischenstopps (WC, Café, Shop …).

## 2. Technischer Aufbau

- **Ein File:** `index.html` (= `v2.html`), ca. 218 KB. Enthält HTML, CSS (im `<style>`), SVG-Icon-Sprite (inline `<symbol>`), JavaScript (im `<script>`).
- **Bilder:** Logo und Terminal-Foto sind als **Base64-Data-URLs** eingebettet (`const logo`, `const terminalPhoto`). Daher die Dateigröße.
- **Kein Framework** (kein React/Vue), kein Bundler. Reines **Vanilla JS**.
- **Layout:** Mobile-first, `max-width: 560px`, `100dvh`. Auf größeren Screens zentriert mit abgerundetem „Geräterahmen".
- **Overlay-System:** Ein `<dialog id="overlay">` wird per `showModal()` geöffnet. Es gibt drei Darstellungsmodi:
  - `.full` → **Vollbild** (nur Erststart/Einführung und die Live-Navigation),
  - `.frame` → normaler Dialog (im Erststart-Kontext),
  - `.frame.win` → **echtes Fenster/Bottom-Sheet** (ab dem 2. Mal; nicht bildschirmfüllend, oben abgerundet, mit Griff).
- **Zustand:** ein globales Objekt `state` (siehe 5.). `render()` liest `state` und baut die DOM-Bereiche neu (`#screen`, `#tabs`, `#overlay`).

## 3. Ausführung / Betrieb

- **Lokal/Public:** GitHub Pages `https://eferle.github.io/gate2gate-demo/` (Wurzel = `index.html` = V2), zusätzlich `.../v2.html`.
- **LAN:** `http://192.168.4.87:3414/` (statischer Server, `mali-gate2gate.service`), Datei im Ordner `site/`.
- **Privat:** Repo `eferle/gate2gate` (Ordner `site/`).
- Kein Server-Code nötig: Datei im Browser öffnen genügt. Der kleine Node-Server liefert nur die Datei aus.

## 4. Datenmodell (statische Demo-Daten)

- **Gates:** `gates = {B4:[x,y], B7:[x,y], B12:[x,y]}` — Koordinaten auf dem Terminalplan (SVG `viewBox 0 0 640 1030`).
- **Gehzeiten je Gate/Modus:** `gateMinutes = {B4:{fast:10,quiet:13,stepFree:12}, B7:{fast:8,quiet:10,stepFree:9}, B12:{fast:6,quiet:8,stepFree:7}}`.
- **Routen (SVG-Pfade):** `routes[gate]` mit `fast`, `quiet`, `stepFree`. Daraus werden Distanz/„noch X m" berechnet (`METERS_PER_UNIT = 1.1`).
- **Orte (`points`):** Liste von Terminal-Orten mit `{id,type,x,y,label,crowd,minutes,product?,price?,coupon?,key?}`. `type` ∈ `wc`, `coffee`, `shop`, `hotel`, `chill`, `cart`. Beispiele: „Kaffee am Gate" (Cappuccino, 3,90 €, Coupon GATE10), „WC am Gate B12", „Espresso Bar B12", „Terminal Café".
- **Beispielflüge (`demoFlights`):** 4 Flüge mit `pax` (Name, Geburtsjahr), z. B. `LH 2055` (München, Gate B12, Boarding 14:35, Anton Berger, 1958). Aus dem Geburtsjahr werden Alter/Bedingungen abgeleitet.
- **Roboter (`ROBOTS`):** `guide` = „Begleitroboter" (Kapazität 4), `porter` = „Gepäckroboter" (Kapazität 6).
- **Profiloptionen (`PROFILE_OPTS`):** `stepFree`, `kids`, `alter`, `luggage`, `time`, `calm` (Labels/Erklärtexte im Code).
- **Konstanten:** `TRANSFER_MINUTES = 58` (Puffer bis Boarding), `MAX_FLIGHTS = 6`, `FILTER_ORDER = [wc,coffee,shop,hotel,chill,cart]`.

## 5. State & Persistenz

Zentrale Felder in `state`:

- Navigation/Tab: `tab` (`map`|`trip`|`discover`), `sheet` (`peek`|`mid`|`full`).
- Reise: `gate`, `mode` (`fast`|`stepFree`|`quiet`), `stops[]`, `flights[]`, `active`, `arrived`, `dest` (Ziel-Ort bei „Navigation starten" aus Entdecken), `tripSource` (`manual`|`scan`).
- Dialog: `dialog` (z. B. `welcome`, `target`, `scan`, `gateinput`, `robot`, `place`, `camera`), `item` (aktuell geöffneter Ort), `notice`, `toast`.
- Profil: `profile` = `{name, birthYear, gender, ageVerified, disabilityVerified, conditions[]}`.
- Guide-Reisebegleiter: `guided`, `guideStarted`, `gstep` (`route`|`stops`|`profile`|`robot`|`ready`), `guideDone`, `onboarded`, `robot`, `robotTouched`, `robotAfterTarget`.
- Entdecken: `discover` (Kategorie), `filter`, `term`, `crowd`, `sort`.

**localStorage-Schlüssel** (Persistenz über Reloads):
- `gate2gate-profile` → JSON des Profils.
- `gate2gate-onboarded` = `"1"` → Erststart/Einführung wurde gesehen.
- `gate2gate-guided` = `"1"` → Reisebegleiter wurde mindestens einmal durchlaufen (**steuert Vollbild vs. Fenster**).
- `gate2gate-flights` → gespeicherte Flüge.
- `gate2gate-trip` = `"saved"` → Merker, dass eine Reise existiert.

Wichtig: Schlägt `localStorage` fehl (privater Modus), läuft die App weiter, aber ohne Persistenz.

## 6. Screens & Grundgerüst

- **Kopf (Karte):** Marke „Gate2Gate", Konto-Button (`Anmelden`/Profilname), Suchfeld („Ort, Gate oder Flug suchen"), „Scan"-Button, Filter-Pills (WC, Essen & Trinken, + Kategorien).
- **Karte:** SVG-Terminalplan mit Gate-Pins, Orts-Pins (Zwischenstopps farblich markiert), Routenlinie; Zoom-Tools (+, −, ⟲); Toasts (z. B. „Noch 58 Min. bis Boarding").
- **Sheet (Bottom-Sheet auf der Karte):** Kontext-Inhalt je nach Zustand (Reise planen, aktive Route, Navigation zu Ort, Kategorieliste). Höhen-Detents `peek/mid/full`, per Griff zyklisch umschaltbar.
- **Tabs:** `Karte`, `Reise`, `Entdecken`.
- **Reise-Tab:** Liste der Flüge (`flightCard`), Roboter-Karte, „Anschluss hinzufügen"/„Flug manuell hinzufügen".
- **Entdecken-Tab:** Kategorie-Pills, Filter (ruhig/besucht), Sortierung (Preis/Nähe), Ortsliste.
- **Dialog/Overlay:** modale Fenster für Scan, Gate-Eingabe, Ort-Details, Profil, Roboter, Einführung, Reisebegleiter, Live-Navigation.

## 7. Flows im Detail

### 7.1 Erststart vs. Wiederholung (wichtig!)
- **Erststart** (kein `gate2gate-onboarded` und keine Reise): Die **Einführung** startet **im Vollbild**: „Hey 👋" → „Reise hinzufügen" (Vollbild, wie im Screenshot) → Reisebegleiter (Vollbild) → Live-Navigation (Vollbild).
- **Ab dem 2. Mal** (`gate2gate-guided` gesetzt): **keine Vollbild-Einführung mehr**. Dieselben Fragen und derselbe Aufbau, aber als **Fenster/Bottom-Sheet** (`.frame.win`, nicht bildschirmfüllend, mit Griff). Der Reisebegleiter ist dann **nicht überspringbar** (kein „Überspringen — nur die Karte zeigen").

### 7.2 Reise hinzufügen (Anschluss)
Dialog „Reise hinzufügen" mit zwei Wegen:
- **Bordkarte scannen** (simuliert): zeigt Scan-Ergebnis (Flug, Gate, Pax), danach „Speichern".
- **Gate eingeben** (manuell): Gate wie `B12` (Groß/Kleinschreibung egal), optional Flugnummer.
- „Abbrechen"; „Auf Karte zeigen" schließt den Dialog und springt zur Karte.

### 7.3 Profil & Verifizierung
- Konto-Button öffnet „Anmelden & Profil" (iOS-Stil): Name, Verifizier-Zeilen.
- **Personalausweis scannen** → setzt `ageVerified`, übernimmt Alter (Demo: 64) und Geschlecht.
- **Behindertenausweis scannen** → setzt `disabilityVerified`, ergänzt Bedingung `stepFree`, schaltet Modus auf „barrierefrei".
- Der Profil-Schritt im Reisebegleiter heißt **„Profil vervollständigen"** und erscheint bei **manueller** Gate-/Flug-Eingabe **so lange, bis das Alter verifiziert ist** (nicht beim Scan-Weg).
- Profil wird in `localStorage` gespeichert.

### 7.4 Reisebegleiter-Guide
Schritte (State `gstep`): `route` → `stops` → optional `profile` → optional `robot` → `ready`.
- **route:** „Womit möchtest du gehen?" — Schnell/Barrierefrei/Ruhiger (mit Minuten). Erststart: mit „Überspringen" (nur Karte); Wiederholung: ohne Skip.
- **stops:** Zwischenstopps vorschlagen (WC, Essen …), Kategorien, „mehr/weniger". Optional.
- **profile:** „Profil vervollständigen" nur bei manueller Eingabe und unverifiziertem Alter.
- **robot:** „Alles bereit?" → Roboter empfehlen (wenn berechtigt) oder „Ohne Roboter".
- **ready:** „Alles bereit, <Name> 🎉" mit Untertitel und Zusammenfassung, Button „Navigation starten".

**Berechtigung Roboter** (`robotAvailable()`): `stepFree` ODER `kids` ODER `alter` in `profile.conditions`. Diese Bedingungen entstehen durch **Scan der Bordkarte** (Alter/Kinder aus Pax-Daten) **oder** durch **Verifizierung** (Perso → `alter`, Behindertenausweis → `stepFree`).
- **Regel (bestätigt):** Verifiziertes Profil ⇒ Roboter **immer** anbieten (auch ohne Flug). Unverifiziert ⇒ nur, wenn Bordkarten-Daten eine Berechtigung ergeben.

### 7.5 Treffpunkt & Roboter
- Treffpunkt-Demo: **„Info-Schalter B"**, Roboter kommt „in ca. 4 Min.".
- Auf „Alles bereit" steht im **Untertitel**: „Du triffst dich am Treffpunkt (Info-Schalter B) mit deinem Begleitroboter." (kein separater Detail-Zusatz mehr).
- In der **normalen Navigation** erscheint der Treffpunkt als eigener Eintrag.

### 7.6 Navigation
Zwei Ebenen:
1. **Normale Navigation** (Karte + Wegbeschreibung / Reise): Liste der Schritte mit Metern („noch X m"), **Zwischenstopps blau hervorgehoben**, **Roboter-Treffpunkt** als Eintrag. Button „Navigieren (Schritt für Schritt)".
2. **Live-Navigation** (`cameraView`): bildschirmfüllend, Foto-Hintergrund, große Richtungsanzeige („Noch X m geradeaus"), unten eine Leiste mit Ebene, aktuellem Schritt und **Ankunftszeit** („Ankunft HH:MM") + „Nächster Stopp".

„Navigation starten" (aus „Alles bereit") führt **zuerst in die normale Navigation**, nicht direkt in die Live-Navi. Die Live-Navi öffnet man dort bewusst.

**Ebene pro Ort:** Aus der y-Position abgeleitet (`placeLevel`): `y ≤ 420` → „Ebene 2 · Pier", `y ≥ 780` → „Ebene 0 · Verkehr", sonst „Ebene 1". Gates liegen auf Ebene 2 (Pier).

### 7.7 Entdecken
- Kategorien (WC, Cafés, Shops, Hotels, **Ruhebereiche** (früher „Chill"), Gepäckwagen).
- Ort antippen → Detail-Dialog. Aktionen **je nach Zustand**:
  - **Reise/Gate vorhanden** → **„+ Als Zwischenstopp hinzufügen"** (Ort wird Stopp der Route).
  - **Noch keine Reise** → **„Navigation starten"** (echte Navigation zu diesem Ort: eigene Wegbeschreibung mit Metern, Live-Navi mit Ziel = Ort, Ankunftszeit/„Nächster Stopp" = Ort, Ziel-Banner „Navigation zu …" mit ✕).
  - **„Auf Karte zeigen"** → schließt den Dialog und zeigt die **Übersicht** (Liste der Orte der Kategorie, z. B. die 4 Cafés) auf der Karte.
- Im **Navigationsmodus** (Ziel-Ort aktiv) wird die Kategorie-/Empfehlungsliste **ausgeblendet** — es bleibt nur die Navigation. Gilt für alle Kategorien.
- Coupons: Orte können Rabatt-Coupons zeigen (z. B. „GATE10 – 10 %").

### 7.8 Ankunft
- „Ankunft simulieren" beendet die Route, zeigt „Am Gate … angekommen", setzt den Roboter zurück; „Route schließen" räumt auf.

## 8. UI / Design-System

- **Farben:** Primärblau `#0a5aff`/Akzent, dunkles Navy `#0d1424` für Flächen/Banner, helles Grau für Hintergründe; Status grün für „verifiziert".
- **Typografie:** System-Sans (`-apple-system, Segoe UI, …`), kräftige Überschriften, sekundärer Grauton für Untertitel.
- **Komponenten:** Karten (`.card`), Zeilen (`.li`), „Stopcard", Buttons `b1` (primär, blau), `b2` (sekundär), `b3` (Text), Pills/Chips, Sheet mit Griff, Dialog mit Titel + Schließen.
- **Profil im Apple/iOS-Stil:** gruppierte Inset-Listen (`.iolist`), Abschnitts-Header (PERSON, VERIFIZIERUNG, DEINE VORTEILE), Zeilen mit Icon-Kachel, „Scannen ›" bzw. grünem Haken.
- **Live-Navi:** dunkles Overlay über Terminal-Foto, großer Richtungspfeil, weiße Karte oben.

## 9. Actions-Referenz (Event-Delegation)

Alle interaktiven Elemente tragen `data-action="…"`. Der zentrale `click`-Handler verzweigt (Auszug, nicht abschließend):

- Tabs/Filter: `tab-map|trip|discover`, `filter-<typ>`, `discover-<typ>`, `cats-open`, `cat-<typ>`, `cat-all`, `term-clear`, `sheet-cycle`, `zoom-in|out|reset`.
- Ort/Entdecken: `open-<id>`, `show-<id>` (Übersicht), `add-place` (Zwischenstopp), `nav-place` (Navigation starten), `dest-clear`.
- Reise: `target` (Reise hinzufügen), `manual`, `scan`, `scan-result`, `save-scan`, `scan-more`, `gateinput`, `confirm`, `remove-flight`, `trip-gate`, `trip-stops`, `trip-robot`, `start`, `start-anyway`, `edit-route`, `arrive`, `clear-route`, `just-gate`.
- Modus: `fast`, `stepFree`, `quiet`.
- Profil: `login`, `logout`, `verify-age-top`, `verify-disability-top`, `welcome-open` (Reisebegleiter erneut), `welcome-plan`, `welcome-later`.
- Guide: `guide-pick`, `guide-next`, `guide-exit` (nur Erststart), `guide-profile-open`, `guide-profile-back`, `guide-cat`, `guide-more-stops`, `guide-less-stops`, `guide-start`.
- Roboter: `robot`, `robot-scan`, `call-<id>`, `meet`, `cancel-robot`, `robotOffer`.
- Sonstiges: `camera` (Live-Navi), `close`, `toast-close`, `timehint`, `timehint-open`, `coupon`.

## 10. Regeln & Invarianten (wichtig für korrektes Verhalten)

1. **Erststart ≠ Wiederholung:** Vollbild nur beim ersten Durchlauf; danach Fenster (`gate2gate-guided`).
2. **Nicht überspringbar ab dem 2. Mal:** kein `guide-exit` im Wiederholungs-Guide.
3. **Profil-Prompt:** „Profil vervollständigen" nur bei manueller Eingabe (`tripSource=manual`) und `!ageVerified`.
4. **Roboter:** `robotAvailable()` = `stepFree||kids||alter`; verifiziert ⇒ immer, sonst nur aus Bordkarten-Daten.
5. **Navigation:** „Navigation starten" ⇒ normale Navigation; Live-Navi nur bewusst.
6. **Entdecken:** mit Gate ⇒ Zwischenstopp; ohne Reise ⇒ echte Navigation zum Ort; „Auf Karte zeigen" ⇒ Übersicht; Navigationsmodus blendet die Liste aus.
7. **Ebene** ortsabhängig (nicht fix Ebene 2).
8. **Kein Backend, keine echten Scans** — Simulation.

## 11. Grenzen / was die Demo NICHT ist

- Keine echte Kamera/OCR (Bordkarte/Ausweis sind Demo-Trigger).
- Keine echte Karten-/Routing-Engine; Routen sind SVG-Pfade, Distanzen approximiert.
- Keine Nutzerkonten/Authentifizierung; „Anmelden" = lokales Profil.
- Keine Server-Persistenz; nur `localStorage` (pro Browser/Gerät).
- Keine Barrierefreiheits-Zertifizierung; UI ist bewusst barrierearm, aber nicht audit-getestet.

## 12. Glossar

- **Gate:** Abfluggate (B4/B7/B12 im Demo).
- **Boarding:** Zeitpunkt des Einsteigens.
- **Zwischenstopp:** optionaler Ort (WC, Café, Shop …) auf dem Weg.
- **Reisebegleiter:** geführter Planungs-Flow (Route, Stopps, Profil, Roboter, bereit).
- **Treffpunkt:** Ort, an dem der Begleitroboter wartet (Demo: Info-Schalter B).
- **Porter/Gepäckroboter:** transportiert Gepäck; **Begleitroboter:** begleitet.
- **Live-Navigation:** bildschirmfüllende Schritt-für-Schritt-Navigation mit Foto und ETA.

## 13. Quellen / Struktur

- `index.html` (= `v2.html`): komplette App (HTML+CSS+JS+Assets).
- `DOKU.md`: diese Dokumentation.
- `README.md`: kurze Projektnotiz.
- Public: `https://eferle.github.io/gate2gate-demo/`
- Privat: Repo `eferle/gate2gate`, Ordner `site/`.
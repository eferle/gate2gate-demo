# Gate2Gate

Klickbarer, mobil optimierter Prototyp für einen Uni-Pitch — eine Flughafen-App für Umstiege.

**Ansehen:** <https://eferle.github.io/gate2gate-demo/>

- **Karte:** Suchleiste im Google-Maps-Stil oben („Ort, Gate oder Flug suchen“), daneben ein klar abgesetzter **Scan**-Knopf; darunter Chips **WC** und **Essen & Trinken** mit Orten als Liste (Name, Preis, Auslastung). **Anmelden/Profil** oben rechts (schwerbehindert, gehbehindert, mit Kind unterwegs, älter) — daraus folgen barrierefreier Weg und Roboterempfehlung. Route je Gate (schnell / barrierefrei / ruhig); **Zeitplan** der Zwischenstopps mit dicken Uhrzeiten und Coupons am jeweiligen Stopp; Kamera-Navigation.
- **Reise:** Anschlüsse speichern (Bordkarten-Scan simuliert), **Zwischenstopps hinzufügen und sehen**, Anschlüsse verschwinden bei Zielankunft automatisch.
- **Entdecken:** Cafés, Shops, Hotels, Chill-Bereiche mit Preisen, Auslastung, Coupons und Sortierung.
- **Roboter:** Nach dem Scan **Strecke planen** als großer Knopf. Roboter gibt es nur, wenn im Profil etwas ausgewählt ist — **Begleitroboter** (mit Bildschirm) oder **Gepäckroboter**, in den Knöpfen steht jeweils die Gepäckmenge; der passende wird empfohlen.

Alles ist simuliert: Terminalplan, Flugstatus, Preise, Scan und Roboter. Kein Login bei einem Konto, keine echten Daten — das optionale Profil bleibt im eigenen Browser (localStorage).

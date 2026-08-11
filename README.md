# Rutiner & drift

Personlig hverdags-tracker som én selvstændig HTML-fil — ingen build, ingen server, ingen frameworks.

## Funktioner

- **I dag** — daglige rutiner grupperet i morgen/dag/aften, med afkrydsning der nulstilles hver nat, 7-dages prikhistorik og streak-tæller.
- **Sidst gjort** — ting uden fast rytme (skifte sengetøj, tjekke dæktryk osv.). Viser dage siden sidst, med valgfrit interval der driver en fremdriftsbjælke og sortering efter, hvad der trænger mest.

## Brug lokalt

Åbn `rutiner-og-drift.html` direkte i en browser. Data gemmes i browserens `localStorage` under nøglen `hverdag:rutiner-drift` — det bliver altså liggende i den browser/enhed, du bruger, og synkroniserer ikke på tværs af enheder.

## GitHub Pages

Siden er statisk og kan udgives direkte via GitHub Pages (Settings → Pages → Deploy from branch). Koden er offentlig, men dine rutine-data er det ikke — de ligger kun lokalt i din browser og bliver aldrig sendt nogen steder.

Kan tilføjes til hjemmeskærmen på mobil ("Føj til hjemmeskærm") for at åbne som en app uden browser-kant.

## Mulige næste skridt

Registrere "gjort i går", eksport/import af data, notifikationer, eller en månedsoversigt over streaks.

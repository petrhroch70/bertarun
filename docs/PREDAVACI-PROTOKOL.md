# Předávací protokol: Bertarune

- **Repozitář:** `petrhroch70/bertarun`
- **Datum předání:** 22. 12. 2026
- **Předává / přebírá:** Claude / tým agentů Google Gemini
- **Riziko:** žádné

## 1. Účel a stav

Bertarune, parodická hra pro Berta. Hotová, bez nasazení, veřejný repozitář. Výchozí větev `claude/deltarune-parody-bert-61k70j`, commit `97e00d9` (11. 9. 2026).

## 2. Ověřeno při předání

Hra spuštěna v prohlížeči bez chyb. Zkoušena prohra a výhra s bossem i Martinem a ovládání nabídky v souboji; celý příběh jsem neprošla od začátku do konce. Spuštění: `python3 -m http.server 8000`.

## 3. Architektura

`js/data.js` obsah, `overworld.js` mapa a pohyb, `battle.js` souboje, `sprites.js` kreslení, `audio.js` hudba, `main.js` stavy hry. Bez závislostí a sestavení.

## 4. Pravidla

Grafika a hudba jsou vlastní, nic nepřebírat z Deltarune ani Undertale. Repozitář je veřejný: žádná příjmení, fotografie ani údaje o dětech.

## 5. Opraveno při předání

1. **Po prohře s bossem nebo Martinem postava zmizela a hra nešla dohrát.** Teď zmizí až po výhře.
2. Nabídka v souboji je svislá, ale fungovaly jen šipky vlevo a vpravo. Fungují i nahoru a dolů.
3. Po souboji se vrátí hudba místnosti.
4. Rychlost chůze už nezávisí na obnovovací frekvenci monitoru.
5. Po přepnutí okna se nezasekne držená klávesa. Zásoba svačin se po prohře nesnižuje.

## 6. První úkol pro Gemini

**Zkouška nanečisto celého postupu:** spustit hru, zahrát první souboj, navrhnout jedno malé vylepšení, po schválení ho udělat ve větvi `gemini/…` a otevřít pull request.

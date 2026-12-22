# Bertarune: Pokyny pro agenty

**Stav:** hotová hra, bez nasazení. **Kde běží:** spouští se místně. **Ostrá větev:** `claude/deltarune-parody-bert-61k70j`.

## Čti v tomto pořadí

1. `docs/PREDAVACI-PROTOKOL.md` (stav, architektura, pasti, otevřené body)
2. `README.md`

## Příkazy

```bash
python3 -m http.server 8000
```

## Nepřekročitelná pravidla

- Repozitář je veřejný: žádné osobní údaje dětí.
- Nic nepřebírej z Deltarune ani Undertale.

## Postup práce

1. Stáhni aktuální stav, zkontroluj otevřené větve a pull requesty.
2. Popiš návrh a dopad, počkej na schválení od Petra Hrocha. Potom pracuj samostatně v jeho rozsahu.
3. Větev `gemini/<ukol>` z `claude/deltarune-parody-bert-61k70j`, nikdy přímý push do `claude/deltarune-parody-bert-61k70j`.
4. Spusť testy a sestavení. Uváděj jen výsledky, které jsi viděl.
5. Pull request: co, proč, jak ověřeno, co zbývá, jak vrátit. Slučuje Petr, nebo ty na jeho výslovný pokyn.
6. Když změna mění stav projektu, uprav i `docs/PREDAVACI-PROTOKOL.md`.

**Jen s výslovným souhlasem:** nasazení, ostré migrace, mazání, `push --force`, DNS, ceny, právní texty, e-maily lidem.
**Nikdy:** hesla a klíče v repozitáři nebo chatu, osobní údaje z ostré databáze.

Komunikuj česky, tykej, stručně, bez lichocení. Nejistotu přiznej. Čeština podle ČSN 01 6910.

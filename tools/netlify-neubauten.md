# Netlify-Neubauten (Credit-Zähler)

Jeder Push OHNE „[skip netlify]“ startet einen Neubau (ca. 15 von 300 Credits im Monat).
Regel des Betreibers: Die 300 Credits dürfen nicht erreicht werden → höchstens 12 Neubauten pro Monat,
höchstens 1 pro Tag, nur bei wichtigen Inhalten. Jeden Neubau hier im selben Commit eintragen.
Die echten Zahlen stehen bei Netlify unter Team settings → Billing → Usage (dort auch das Datum, an dem die Credits zurückgesetzt werden).

## November 2026
- bis 18.11.: geschätzt 7 Neubauten (Einrichtung, Probelauf, Startseite, Rechtstexte, Clips, Zurück-Knopf/News) – mit Netlify Usage abgleichen
- 18.11.: Neubau, damit die Registrierung den genauen Fehlergrund (Code) anzeigt (Fehlersuche Registrierung)
- 18.11.: Neubau mit Fix: Supabase-Adresse wird auf den Grundteil gekürzt (Registrierung scheiterte mit HTTP 404)
- 18.11.: Neubau: Kanal-Links bei „GTA 6 Clips“, Knopf „Etwas mitteilen“, keine Mindestlänge mehr (Datenbank Teil 3 nötig)
- 18.11.: Neubau: Knöpfe „Ich habe eine Frage…“ / „Ich möchte etwas mitteilen…“ auf Startseite, Community und Fragen
- 19.11.: Neubau: Handy-/iPad-Menü repariert (Safari zeigte nur das Suchfeld), Login/Registrieren auf Handy und iPad sofort sichtbar → Stand geschätzt 12 von 12
- 19.11.: Neubau (zweiter heute, auf ausdrücklichen Wunsch des Betreibers): 21 Symbole (Anzeige, Fahndung, Kampf), eigene Skizze von Leonida mit den 6 Regionen, erste Mission „Gone Fishing“, Release-News, Zurück-Knopf überall → Stand geschätzt 13 (ca. 195 Credits + Besucher). Ab jetzt nur noch nach Rücksprache mit dem Betreiber.
- 19.11.: Neubau (dritter heute, auf ausdrücklichen Wunsch des Betreibers „sehr echt nachbauen“): Symbole als eigene Zeichnungen im Spiel-Look, eigene Leonida-Karte aus gemeinfreien Natural-Earth-Daten, Missionen Prolog, Gear Up, Lab Fees → Stand geschätzt 14 (ca. 210 Credits + Besucher). Im November nur noch nach Rücksprache.

## Dezember 2026
- 01.12.: Neubau (am 29. und 30.11. angekündigt, kein Einspruch des Betreibers): alle 14 wartenden Updates vom 19.–30.11. (Liste unten) plus Tagesupdate 01.12. (Mission „What's in the Bag?“, neue Suchbegriffe) → Stand 1 von 12 (ca. 15 Credits + Besucher)

## Wartet auf den nächsten Neubau (schon im Code, noch nicht online)
- 02.12.: Tagesupdate: Missionen „Just Moved In“ und „Girl's Trip“ (Kapitel 2, starke Spoiler), Kontakt Vicki, neue Suchbegriffe. Mit [skip netlify] hochgeladen.

## Mit dem Neubau am 01.12. online gegangen
- 19.11.: Quellen auf der Website ausgeblendet (Symbole, Personen, Missionen, News, Karte) – Wunsch des Betreibers; Quellen bleiben intern in den Daten. Mit [skip netlify] hochgeladen, geht beim nächsten Neubau online (oder sofort per Netlify „Trigger deploy“).
- 19.11.: Prüfung der ganzen Seite: Beispiel-Geheimnisse entfernt (ehrlicher Hinweis statt Demo-Einträgen), doppelte Logo-IDs behoben, 404-Seite mit eigenem Titel, Überschriften-Reihenfolge für Screenreader, Beispiel-Fragen nur noch ohne Datenbank, zwei veraltete Texte angepasst. Mit [skip netlify] hochgeladen.
- 20.11.: Tagesupdate: 7 neue Personen (Brian Heder, Cal Hampton, Boobie Ike, Dre'Quan Priest, Real Dimez, Raul Bautista, Mechaniker Joey), neue Mission „Just a Scratch“, Tipp zu „Lab Fees“, neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 20.11.: Große Recherche-Runde: 9 Geheimnisse (u. a. Skunk Ape/Bigfoot, UFO, Ostereier auf dem Funkturm, Sammelkarten), neue Seiten „Fahrzeuge“ und „Waffen“ mit eigenen Zeichnungen, Missionen „Unwanted Attention“ und „Pipework“, Kontakt Kirk, 4 neue Karten-Marker, News-Beitrag, Startseite mit 8 Kacheln. Mit [skip netlify] hochgeladen.
- 21.11.: Tagesupdate: Missionen „Hey Arnold!“ und „Coming Home“, neues Symbol „Suchgebiet der Polizei“, Kontakt Donnie, News zu den (geschätzten) Verkaufszahlen, neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 22.11.: Tagesupdate: Missionen „Feng Shui“ und „Clean Up After Donnie“, Fast-&-Furious-Auto jetzt bestätigt (Garage auf Vespucci Island), Donnie ergänzt, neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 23.11.: Tagesupdate: Mission „Island Dreams“ (Tauchgang, Schatzsuche, Hai), Kontakt Kenton Rees, neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 24.11.: Tagesupdate: Mission „Tourist Trap“ (starke Spoiler, Warnung: vorher speichern und Bargeld ausgeben), neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 25.11.: Tagesupdate: erste Nebenmissionen („Get Shirley's Rum“, „Steal the Scooter“, „Search for the Skunk Ape“ – letztere unbestätigt), Kontakt Shirley, Hinweis im Skunk-Ape-Geheimnis, neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 26.11.: Tagesupdate: Nebenmission „Search for Tree Effigies“, Ratgeber „Speichern, schlafen, Unterschlupf“ (News), neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 27.11.: Tagesupdate: erste Aktivität „Angeln“, Nebenmission „Help Kirk Find Mr. Mangrove“ (unbestätigt, starke Spoiler), neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 28.11.: Tagesupdate: Kapitel 1 komplett – Missionen „Home Sweet Home“ und „Discharge Time“ (starke Spoiler), Kontakt Andy, neue Suchbegriffe (Krankenhaus, Fokus, Feuer). Mit [skip netlify] hochgeladen.
- 29.11.: Tagesupdate: Nebenmission „Get Lucia's Clothes“, Ratgeber „Beute-Taschen und Hehler“ (News), Andy und „Coming Home“ ergänzt, neue Suchbegriffe. Mit [skip netlify] hochgeladen.
- 30.11.: Tagesupdate: Nebenmission „Veteran Hunted“ (Einstieg ins Jagen), Kontakt Bret Vogel, neuer Kartenpunkt „Brets Jagd-Geschäft“, Angeln ergänzt, neue Suchbegriffe. Mit [skip netlify] hochgeladen.

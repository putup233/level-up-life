# LEVEL UP LIFE

## Game Design Document -- Konzept- und Entwicklungsgrundlage

**Dokumentstatus:** Konzeptfassung 1.0\
**Projekt:** Private, kostenlose Fitness- und Anime-RPG-Web-App\
**Zielplattform:** iPhone, zuerst als installierbare PWA über Safari und
GitHub Pages\
**Sprache:** Deutsch\
**Leitprinzip:** Reale Fitness, Gesundheit, Erholung und persönliche
Entwicklung stehen immer im Mittelpunkt. Die RPG-Welt motiviert und
belohnt diese Entwicklung, ersetzt sie aber niemals.

------------------------------------------------------------------------

# 1. Projektvision

Level Up Life verbindet eine echte Fitness-App mit einer umfangreichen
Anime-Fantasy-RPG-Erfahrung. Der Nutzer begleitet einen eigenen
3D-Charakter, entwickelt eine Fantasy-Welt, erkundet Regionen, begegnet
NPCs, tritt einer Gilde bei, sammelt Haustiere und erlebt
Echtzeitkämpfe.

Der Kern bleibt jedoch das reale Leben:

-   Training und persönliche Bewegung dokumentieren.
-   Kraft, Ausdauer und körperliche Entwicklung nachvollziehen.
-   Schlaf und Regeneration berücksichtigen.
-   Ernährung und Trinkverhalten erfassen.
-   Eigene Ziele setzen und ohne Bestrafung anpassen.
-   Fortschritte langfristig sichtbar machen.

Die Spielwelt übersetzt reale Fortschritte in Motivation: XP, Gold,
Titel, kosmetische Belohnungen, Rangaufstiege, neue Gebiete und
Charakterentwicklung.

## 1.1 Grundregeln

1.  Fitness ist das Fundament der App.
2.  Erholung ist ein positiver Bestandteil des Fortschritts.
3.  Ruhetage, Krankheit, Pausen oder verpasste Einheiten werden nicht
    bestraft.
4.  Gewichtszunahme ist nicht automatisch negativ; Muskelaufbau, Kraft,
    Umfänge und Wohlbefinden zählen ebenfalls.
5.  Die App darf nicht zu Übertraining, extremen Diäten oder ungesunden
    Verhaltensweisen motivieren.
6.  Private Daten bleiben auf dem iPhone.
7.  Keine Werbung, keine In-App-Käufe, keine Abonnements und keine
    kostenpflichtigen KI-APIs.
8.  Der Nutzer behält die Kontrolle über seinen Trainingsplan und seine
    Daten.

# 2. Zielplattform und technische Leitplanken

## 2.1 Erste Zielversion

Die erste Zielversion ist eine mobile Web-App, die über GitHub Pages per
HTTPS bereitgestellt und in Safari zum Home-Bildschirm hinzugefügt wird.

Geplante Eigenschaften:

-   Mobile-first-Layout für iPhone.
-   Installierbare PWA-Struktur.
-   Offline-Fähigkeit dort, wo Browser- und Service-Worker-Unterstützung
    es zulassen.
-   Lokale Datenspeicherung.
-   Touch-Steuerung für die 3D-Welt.
-   Schrittweise Erweiterung statt eines vollständigen Großspiels in
    einem einzigen Entwicklungsschritt.

## 2.2 Hosting und Kosten

-   GitHub Pages hostet die statischen App-Dateien.
-   Three.js ist die vorgesehene Open-Source-3D-Bibliothek.
-   Es wird kein kostenpflichtiger Server vorausgesetzt.
-   Es wird keine externe KI-API vorausgesetzt.
-   Das Konzept ist auf einen Betrieb ohne laufende Servicekosten
    ausgelegt. Kostenlose Angebote können sich in Zukunft ändern; eine
    dauerhafte Preisgarantie für Drittanbieter ist daher nicht möglich.

GitHub Pages stellt statische Dateien bereit. Es ist kein Backend und
bietet von sich aus keine Benutzerkonten, Datenbank,
Echtzeit-Multiplayer-Funktion oder geräteübergreifende Synchronisierung.

## 2.3 Private Daten und Speicherung

Die persönlichen Daten werden ausschließlich lokal im Browser auf dem
iPhone gespeichert.

Vorgesehen:

-   **IndexedDB** für strukturierte und größere Daten wie
    Trainingseinheiten, Ernährungstagebuch, Körpermaße, Quests, Inventar
    und Spielstände.
-   **LocalStorage** nur für kleine Einstellungen, falls sinnvoll.
-   Export- und Importfunktion für manuelle Backups.
-   Keine Übertragung von Gewichtsverläufen, Fotos, Trainingsdaten oder
    anderen privaten Einträgen an GitHub.

Wichtig: Browserdaten können durch das Löschen von Website-Daten oder in
bestimmten Speicherknappheitsfällen verloren gehen. Eine Backup-Funktion
ist daher Pflicht. App-Updates müssen die bestehende Datenbank erhalten
und Schemaänderungen kontrolliert migrieren.

## 2.4 Projektstruktur

Vorgesehene Struktur für das GitHub-Repository:

``` text
level-up-life/
├── index.html
├── manifest.webmanifest
├── sw.js
├── icon-512.png
├── avatar.png
├── assets/
│   ├── images/
│   ├── models/
│   ├── textures/
│   ├── audio/
│   └── ui/
├── css/
│   ├── base.css
│   ├── dashboard.css
│   ├── world.css
│   └── controls.css
├── js/
│   ├── app.js
│   ├── storage/
│   ├── fitness/
│   ├── nutrition/
│   ├── mentor/
│   ├── rpg/
│   ├── world/
│   ├── combat/
│   ├── pets/
│   └── ui/
└── docs/
    └── GAME_DESIGN.md
```

Die bestehende App mit `index.html`, `avatar.png`, `icon-512.png`,
`sw.js` und `manifest.webmanifest` ist die Ausgangsbasis. Sie soll
erweitert und nicht unnötig neu erstellt werden. Vor größeren Umbauten
wird eine Sicherung angelegt.

# 3. Prioritäten und Entwicklungsphasen

Das Projekt ist umfangreich. Es wird in funktionsfähigen Ausbaustufen
umgesetzt.

## Phase 1 -- Zuverlässiges Fitness-Fundament

-   Bestehende App prüfen und erhalten.
-   Navigation und mobile Oberfläche stabilisieren.
-   Lokale Datenspeicherung auf IndexedDB vorbereiten.
-   Backup-Export und -Import.
-   Trainingsplan mit frei wählbaren Trainingstagen.
-   Trainingsprotokoll mit Sätzen, Wiederholungen und Gewichten.
-   Körperdaten, Umfänge und Fortschrittsverlauf.
-   Schlaf, Schritte, Ernährung und Wasser.
-   Fitness-Dashboard.
-   Erste Merlin-Hinweise auf Basis lokaler Regeln.

**Abnahmekriterium:** Alle Fitnessdaten lassen sich zuverlässig auf dem
iPhone erfassen, anzeigen, sichern und wiederherstellen.

## Phase 2 -- RPG-Status und Belohnungen

-   XP, Gold, Level und Attribute.
-   Fitness- und Bereichsränge.
-   Tages-, Wochen- und Langzeitmissionen.
-   Erfolge und Titel.
-   Belohnungsregeln ohne Druck oder Bestrafung.
-   Verknüpfung realer Fortschritte mit dem Spielstatus.

**Abnahmekriterium:** Reale Fitnessaktionen können nachvollziehbar und
ausgewogen RPG-Fortschritt auslösen.

## Phase 3 -- Erste 3D-Spielwelt

-   Three.js-Grundszene.
-   3D-Charakter als Platzhaltermodell.
-   Joystick-Steuerung.
-   Frei drehbare und zoombare Kamera.
-   Grundbewegungen und Animationen.
-   Eine kleine Startregion.
-   Erste interaktive Gebäude und NPC-Platzhalter.

**Abnahmekriterium:** Die Szene läuft auf dem iPhone mit stabiler,
bedienbarer Touch-Steuerung.

## Phase 4 -- Welt, NPCs und Zuhause

-   Weitere Regionen.
-   Tageszeiten und einfache Tagesabläufe.
-   Wichtige NPCs mit individuellen Daten und Dialogen.
-   Generische Bewohner mit wiederverwendbaren Verhaltensmustern.
-   Hausausbau und Einrichtung.
-   Stadtentwicklung und Bewohner.
-   Haustierbereich.

## Phase 5 -- Haustiere und Gilde

-   Sammlung und Pflege von Haustieren.
-   Drei gleichzeitig aktive Begleiter.
-   Begleiterverhalten in Stadt und Abenteuergebieten.
-   Gildenbeitritt, Ränge, NPC-Mitglieder und Missionen.
-   Lokale Simulation von Gildenaktivitäten.

## Phase 6 -- Kampf, Fähigkeiten und Abenteuer

-   Echtzeitkampfsystem.
-   Waffen, Magie, Ausweichen und Parieren.
-   Combos, Luftangriffe und Finisher.
-   Skilltree und Spezialisierungen.
-   Gegner, Bosse, Dungeons und Beute.
-   Regionale Abenteuer und Hauptgeschichte.

## Phase 7 -- Ausbau und Feinschliff

-   Hochwertigere 3D-Modelle und Animationen.
-   Charakter-Morphs für die visuelle Entwicklung.
-   Mehr Quests, NPC-Geschichten und Gebiete.
-   Leistungsoptimierung.
-   Barrierearme Touch-Bedienung.
-   Umfangreiche Tests und Datenmigration.

# 4. Fitnesssystem -- der Kern von Level Up Life

## 4.1 Persönlicher Trainingsplan

Der Nutzer erstellt und verwaltet seinen Trainingsplan selbst.

Der Nutzer kann:

-   Anzahl der Trainingstage pro Woche selbst bestimmen.
-   Wochentage auswählen und später ändern.
-   Muskelgruppen und Trainingsarten zuordnen.
-   Einheiten verschieben oder auslassen.
-   Eigene Übungen anlegen.
-   Trainingspläne jederzeit anpassen.

Merlin darf auswerten, Hinweise geben und Erholung empfehlen, verändert
aber niemals eigenständig den Trainingsplan.

Ruhetage werden nicht als Versagen gewertet. Verpasste Einheiten führen
nicht zu XP-Verlust, Goldabzug oder Rangverlust.

## 4.2 Professionelles Trainingsprotokoll

Jede Trainingseinheit kann enthalten:

-   Datum und Uhrzeit.
-   Trainingsdauer.
-   Muskelgruppen.
-   Übungsname.
-   Sätze.
-   Wiederholungen.
-   Verwendetes Gewicht oder Widerstand.
-   Pausen und optionale Notizen.
-   Persönliche Bestleistungen.

Auswertungen:

-   Kraftentwicklung pro Übung.
-   Trainingsvolumen.
-   Persönliche Rekorde.
-   Wochen- und Monatsvergleiche.
-   Trainingshäufigkeit.
-   Entwicklung einzelner Muskelgruppen.
-   Langfristige Trainingshistorie.

Berechnungen und Kennzahlen müssen transparent sein. Beispielsweise ist
Trainingsvolumen eine rechnerische Kennzahl und kein vollständiges Maß
für Trainingsqualität oder Muskelwachstum.

## 4.3 Körperentwicklung

Erfassbare Werte:

-   Körpergewicht.
-   Körpergröße als Ausgangswert.
-   Brust-, Taillen- und Hüftumfang.
-   Oberarm- und Unterarmumfang.
-   Oberschenkel- und Wadenumfang.
-   Optionale Körperfett-Schätzung.
-   Optionale subjektive Einschätzungen zu Muskeldefinition, Kraft,
    Ausdauer und Wohlbefinden.

Fotos:

-   Optional und privat.
-   Front-, Seiten- und Rückenansichten.
-   Vergleich zwischen ausgewählten Zeitpunkten.
-   Keine automatische medizinische Bewertung.
-   Fotos bleiben lokal auf dem Gerät.

Die App darf nicht annehmen, dass ein niedrigeres Gewicht immer besser
ist. Kraftzuwachs, Muskelaufbau, Umfangsveränderungen, Ausdauer und
Wohlbefinden müssen gleichberechtigt betrachtet werden.

## 4.4 Schlaf, Schritte und Regeneration

Erfassbar:

-   Schlafenszeit und Aufwachzeit.
-   Schlafdauer.
-   Individuelles Schlafziel.
-   Schrittzahl und persönliches Schrittziel.
-   Subjektive Erholung oder Energie.
-   Ruhetage und leichte Aktivität.

Schritte können zunächst manuell eingetragen werden. Eine spätere
Apple-Health-Anbindung wäre ein separates technisches Vorhaben und wird
nicht für die erste Version vorausgesetzt.

Die App belohnt sinnvolle Erholung und regelmäßige Gewohnheiten. Sie
darf nicht verlangen, dass ein Nutzer trotz Erschöpfung trainiert.

# 5. Ernährungssystem

## 5.1 Erfassung

Die Ernährungserfassung kombiniert drei Wege:

1.  Lebensmittelsuche in einer lokalen Lebensmitteldatenbank.
2.  Eigene Lebensmittel mit selbst eingetragenen Nährwerten.
3.  Eigene Rezepte und gespeicherte Mahlzeiten.

Eine erste lokale Datenbank kann mit einer überschaubaren Auswahl
beginnen und später erweitert werden. Ohne externen Dienst gibt es keine
automatische Garantie für vollständige oder stets aktuelle Produktdaten.

## 5.2 Erfasste Werte

-   Kalorien.
-   Eiweiß.
-   Kohlenhydrate.
-   Fett.
-   Wasser.
-   Mahlzeiten und Snacks.
-   Portionsgrößen und Mengen.
-   Eigene Ernährungsziele.

Nährwerte werden anhand der eingetragenen Mengen berechnet. Die App soll
deutlich machen, wenn Angaben geschätzt oder vom Nutzer selbst
eingetragen wurden.

## 5.3 Planung und Auswertung

-   Frühstück, Mittagessen, Abendessen und Snacks planen.
-   Rezepte und Mahlzeiten speichern.
-   Tages- und Wochenübersichten.
-   Ernährungsgewohnheiten im Zeitverlauf.
-   Persönliche Ziele und Anpassungen.
-   Vorschläge zur ausgewogenen Ernährung.

Es gibt keine Bestrafung für einzelne Mahlzeiten oder Tage. Keine
extremen Kalorienziele und keine Förderung riskanter Diäten.

# 6. Merlin -- universeller Mentor

Merlin begleitet Fitness, Ernährung, Regeneration und die
Fantasy-Spielwelt.

## 6.1 Persönlichkeit

-   Weise und intelligent.
-   Geheimnisvoll und ruhig.
-   Motivierend, aber nicht aufdringlich.
-   Streng, aber fair.
-   Konstruktiv und erklärend.
-   Passt Ton und Schwierigkeit an den Fortschritt an.

## 6.2 Fitnessbegleitung

Merlin kann:

-   Trainings- und Erholungsverläufe zusammenfassen.
-   Auf auffällige Belastungsmuster hinweisen.
-   Schlaf- und Ernährungsgewohnheiten im Zusammenhang betrachten.
-   Persönliche Meilensteine feiern.
-   Wochenberichte und Tagesanalysen erstellen.
-   Vorschläge machen, ohne Entscheidungen zu erzwingen.

## 6.3 Ernährung

Merlin berücksichtigt:

-   Kalorien und Makronährstoffe.
-   Eiweißzufuhr und Mahlzeitenverteilung.
-   Trainingsbelastung und Regeneration.
-   Schlaf und Trinkverhalten.
-   Langfristige Muster statt einzelner Mahlzeiten.

Merlin stellt keine medizinischen Diagnosen und ersetzt keine
medizinische oder ernährungsmedizinische Beratung.

## 6.4 In-Game-Begleitung

Merlin erklärt Regionen, Quests, Fähigkeiten, Gegner, Gilden und
Geheimnisse. Er kann auf wichtige Spielentscheidungen und
Questfortschritte reagieren.

## 6.5 Technische Umsetzung ohne laufende KI-Kosten

Die erste Version verwendet lokal gespeicherte Dialoge, Regeln,
Bedingungen und Auswertungsvorlagen. Dadurch entstehen keine API-Kosten.
Freie Texteingaben können zunächst über einfache lokale Regeln und
Schlüsselwörter verarbeitet werden. Das ist keine unbegrenzt natürliche
KI-Konversation und muss in der App ehrlich dargestellt werden.

Eine spätere lokale KI wäre ein separates optionales Vorhaben und ist
keine Voraussetzung für die App.

# 7. Dashboard und Statusanzeige

Das Dashboard verbindet Fitnessdaten und RPG-Status, ohne den
Fitnessbereich zu verdrängen.

Hauptbereiche:

1.  Charakter und Rang.
2.  Fitnessstatus.
3.  Trainingsübersicht.
4.  Ernährung und Wasser.
5.  Schlaf und Regeneration.
6.  Merlin und persönliche Hinweise.
7.  Aktuelle Missionen und Erfolge.

Das Dashboard zeigt kompakte Zusammenfassungen. Jede Kategorie besitzt
eine Detailansicht mit Verlauf und Statistiken.

# 8. Charakter und visuelle Entwicklung

## 8.1 Grundidee

Der Spielercharakter stellt den Nutzer in der Fantasy-Welt dar. Die
reale körperliche Entwicklung bildet die Grundlage für die visuelle
Veränderung. RPG-Meilensteine können zusätzliche fantastische
Veränderungen freischalten.

## 8.2 Körpermodell

Geplant ist ein riggiertes 3D-Modell mit geeigneten Morph Targets
beziehungsweise Blend Shapes für:

-   Muskelmasse.
-   Muskeldefinition.
-   Schulterbreite.
-   Brust- und Rückenform.
-   Arm- und Beinproportionen.
-   Taille und Körperproportionen.

Die tatsächlichen Veränderungen müssen graduell und plausibel sein. Die
App erkennt Körperzusammensetzung nicht automatisch; visuelle
Anpassungen beruhen auf eingegebenen Werten und Selbsteinschätzungen.

## 8.3 Fantasy-Entwicklung

Durch besondere Level- und Rangmeilensteine können hinzukommen:

-   Magische Aura.
-   Besondere Augen- oder Energieeffekte.
-   Seltene Erscheinungsformen.
-   Fantastische Rüstungen und Kleidung.
-   Übernatürliche Avatar-Entwicklung.

Die reale Körpergröße bleibt unverändert. Eine fantastische
Größenentwicklung des Spielcharakters ist rein spielerisch.

# 9. 3D-Welt und Steuerung

## 9.1 Grafik und Technik

-   Detailreicher Anime-3D-Stil.
-   Three.js als vorgesehene 3D-Engine.
-   Für iPhone optimierte Modelle, Texturen und Effekte.
-   Eine Region wird jeweils geladen, um Speicher und Leistung zu
    schonen.

## 9.2 Steuerung

-   Virtueller Joystick.
-   Frei drehbare Kamera.
-   Zoom per Touch-Geste.
-   Sprint.
-   Springen.
-   Ausweichbewegung.
-   Bewegungsanimationen für Gehen, Rennen, Sprinten, Springen und
    Landen.

Kampfsteuerung erhält eigene gut erreichbare Touch-Schaltflächen.

## 9.3 Regionen

Die Welt wächst schrittweise. Vorgesehene Gebiete:

1.  Startdorf.
2.  Handelsstadt.
3.  Verzauberter Wald.
4.  Nördliche Berge.
5.  Königliche Hauptstadt.
6.  Verlassene Ruinen und Dungeons.
7.  Vulkanisches Ödland.
8.  Verfluchte Lande.

Neue Gebiete werden über Fortschritt, Quests und Erfolge freigeschaltet.
Die Regionen sind eigenständige Bereiche mit Übergängen über Wege, Tore,
Brücken oder Portale.

# 10. NPCs und Dialoge

## 10.1 NPC-Arten

Beispiele:

-   Schmied.
-   Händler.
-   Heiler.
-   Gildenmeister.
-   Magier.
-   Bewohner.
-   Tierzüchter.
-   Wachen.
-   Abenteurer.

## 10.2 Verhalten

Der Nutzer kann Gespräche beginnen. NPCs können außerdem auf den Spieler
zugehen und auf bestimmte Aktionen reagieren.

NPCs besitzen einfache Tagesroutinen, beispielsweise:

-   Arbeiten.
-   Durch die Stadt gehen.
-   In der Taverne verweilen.
-   Nach Hause gehen.
-   Schlafen.
-   Wachenpatrouillen.

Wichtige NPCs erhalten individuelle Namen, Erscheinung, Persönlichkeit,
Hintergrundgeschichte, Quests, Dialoge und Beziehungsentwicklung. Viele
gewöhnliche Bewohner verwenden einfachere wiederverwendbare
Verhaltensmuster, um die Leistung zu schonen.

## 10.3 Beziehungen

Mögliche Stufen:

-   Fremder.
-   Bekanntschaft.
-   Freund.
-   Vertrauter.
-   Enger Freund.

NPCs können sich an wichtige Questentscheidungen und Ereignisse
erinnern. Das geschieht über lokal gespeicherte Spielzustände und
vorbereitete Dialogvarianten.

## 10.4 Dialogsystem

Kombination aus festen Dialogoptionen und begrenzten freien Texteingaben
in ausgewählten Situationen. Ohne externe KI werden freie Eingaben durch
lokale Regeln und vorbereitete Antworten interpretiert. Unbegrenzte,
natürlich generierte Gespräche sind nicht Bestandteil der ersten
kostenlosen Version.

# 11. Haustiersystem

## 11.1 Sammlung und aktive Begleiter

-   Sammlung grundsätzlich unbegrenzt, begrenzt nur durch sinnvolle
    lokale Speicher- und Leistungsgrenzen.
-   Genau drei gleichzeitig aktive Begleiter.
-   Haustiere folgen dem Spieler in Stadt und Abenteuergebieten.
-   Haustiere können sich bewegen, erkunden, sitzen, liegen, spielen und
    miteinander interagieren.

## 11.2 Arten und Seltenheit

Mögliche Arten:

-   Wölfe.
-   Füchse.
-   Drachen.
-   Katzen.
-   Hunde.
-   Magische Wesen.
-   Schattenkreaturen.

Seltenheiten:

-   Gewöhnlich.
-   Ungewöhnlich.
-   Selten.
-   Episch.
-   Legendär.

Jedes Haustier kann Name, Aussehen, Persönlichkeit, Level, Erfahrung,
Fähigkeiten und Entwicklungsformen besitzen.

## 11.3 Pflege

Mögliche Interaktionen:

-   Füttern.
-   Streicheln.
-   Spielen.
-   Trainieren.
-   Schlafen und Ausruhen.
-   Spielzeug und Ausstattung verwenden.

Werte können Hunger, Energie, Vertrauen, Freude und Erfahrung umfassen.
Fehlende Interaktion darf nicht zu Krankheit, Verfall oder Bestrafung
führen. Das System soll freundlich und druckfrei sein.

## 11.4 Haustiere im Kampf

Haustiere kämpfen automatisch und wählen Ziele entsprechend ihrer Rolle
und Fähigkeiten. Sie benötigen keine ständige direkte Steuerung.

Beispielrollen:

-   Frontlinie und Schutz.
-   Magische Unterstützung.
-   Flächenschaden.
-   Heil- oder Stärkungseffekte.

Entwicklung und Evolution können neue Fähigkeiten und Erscheinungsformen
freischalten.

# 12. Kampf- und Fähigkeitssystem

## 12.1 Echtzeit-Actionkampf

Der Kampf ist ein Echtzeit-Action-System mit:

-   Normalangriffen.
-   Combos.
-   Luftangriffen.
-   Spezialfinishern.
-   Waffenwechsel während des Kampfes.
-   Parieren.
-   Ausweichen.
-   Fähigkeiten und Magie.
-   Gegnerischen Angriffsmustern und Bossmechaniken.

Die Steuerung muss auf einem iPhone-Bildschirm praktikabel bleiben. Eine
konfigurierbare Tastenanordnung und gut erkennbare Rückmeldungen sind
anzustreben.

## 12.2 Waffen und Magie

Mögliche Waffen:

-   Schwerter und Großschwerter.
-   Äxte.
-   Hämmer.
-   Dolche.
-   Bögen.

Magie:

-   Feuer.
-   Eis.
-   Blitz.
-   Schatten.

Waffen und Magie können kombiniert werden. Ausrüstung und gespeicherte
Kampfsets sollen wechselbar sein.

## 12.3 Fähigkeiten

Ein verzweigter Skilltree wird durch Levelaufstiege und Fähigkeitspunkte
entwickelt. Weitere seltene Fähigkeiten können über Quests, Dungeons,
Bosse, Erfolge, Gegenstände und Haustierentwicklung freigeschaltet
werden.

Fähigkeitsbereiche:

-   Stärke.
-   Geschicklichkeit.
-   Ausdauer.
-   Magie.
-   Schatten.
-   Verteidigung.

Mögliche Spezialisierungen sind beispielsweise Schattenkrieger,
Kampfmagier, Berserker, Arkaner Bogenschütze und Schattenassassine. Die
endgültige Klassen-/Spezialisierungslogik wird beim Bau des Kampfsystems
konkretisiert und darf bereits getroffene Entscheidungen nicht erneut
unnötig abfragen.

# 13. Rangsystem

Es gibt einen Gesamtrang und separate Bereichsränge.

Vorgesehene Rangstufen:

-   F -- Anfänger.
-   E -- Einsteiger.
-   D -- Lehrling.
-   C -- Fortgeschritten.
-   B -- Experte.
-   A -- Meister.
-   S -- Elite.
-   SS -- Held.
-   SSS -- Legende.

Bereichsränge:

-   Fitness.
-   Kampf.
-   Erkundung.
-   Haustiere.
-   Gilde.

Der Gesamtrang wird aus mehreren Bereichen berechnet. Fitness erhält ein
besonders hohes Gewicht, damit der RPG-Kampffortschritt den Zweck der
Fitness-App nicht verdrängt. Die genaue Gewichtung und
Aufstiegsschwellen werden in einer späteren Balancing-Runde festgelegt.

Rangaufstiege können Abzeichen, Titel, kosmetische Effekte,
Herausforderungen und besondere Prüfungen freischalten.

# 14. Haus und Einrichtung

Das Haus entwickelt sich in Stufen, während der Nutzer Einrichtung und
Gestaltung frei wählen kann.

Mögliche Entwicklungsstufen:

-   Kleines Starterhaus.
-   Eigenes Haus.
-   Villa.
-   Legendäres Anwesen.

Mögliche Räume:

-   Schlafzimmer.
-   Wohnzimmer.
-   Küche.
-   Badezimmer.
-   Fitnessraum.
-   Haustierzimmer.
-   Trophäenraum.
-   Arbeitszimmer.
-   Magischer Raum.

Einrichtung:

-   Möbel kaufen.
-   Möbel platzieren und drehen.
-   Wände, Böden, Farben und Beleuchtung anpassen.
-   Raumgestaltung speichern.
-   Haustierbetten, Spielzeug und Futterstation einrichten.

Freischaltungen können Gold, Quests, Fitnessmeilensteine,
Dungeonbelohnungen, Haustiererfolge und Level verwenden.

# 15. Stadtentwicklung

Die Stadt wächst in Stufen:

1.  Siedlung.
2.  Dorf.
3.  Kleine Stadt.
4.  Stadt.
5.  Hauptstadt.

Der Nutzer schaltet Gebäude und Bereiche durch Fortschritt frei und
entscheidet, welche Gebäude gekauft, platziert und gestaltet werden.

Mögliche Gebäude:

-   Schmiede.
-   Waffen- und Rüstungsladen.
-   Taverne.
-   Trainingshalle.
-   Bibliothek.
-   Magierturm.
-   Markt.
-   Rathaus.
-   Wohnviertel.
-   Tierbereich.

Die Stadt wird als 3D-Umgebung dargestellt. Gebäude sind antippbar und
können Informationen, Händler oder Aktivitäten öffnen. Bewohner und
Haustiere beleben die Umgebung. Eine Tageszeitdarstellung ist
vorgesehen.

# 16. Wirtschaft, Materialien und Herstellung

Es gibt zwei Ressourcentypen:

## Gold

Gold wird hauptsächlich durch reale Fitnessaktivitäten und Missionen
verdient. Es kann für Ausrüstung, Möbel, Haustiere, Gebäude, Dekoration
und andere Käufe verwendet werden.

## Materialien

Beispiele:

-   Holz.
-   Stein.
-   Erz.
-   Magische Kristalle.

Materialien stammen hauptsächlich aus Erkundung, Abenteuergebieten,
Dungeons und Biomen.

Herstellung kombiniert je nach Rezept Materialien und Gold. Mögliche
Gegenstände:

-   Waffen.
-   Rüstungen.
-   Möbel.
-   Haustierausrüstung.
-   Gebäudeverbesserungen.

Es gibt keine Echtgeldwährung und keine Monetarisierungsmechanik.

# 17. Missionen und Erfolge

Missionen:

-   Tägliche Missionen.
-   Wöchentliche Missionen.
-   Langfristige Ziele.
-   Eigene, vom Nutzer erstellte Missionen.

Belohnungen können XP, Gold, Freischaltungen, Titel und kosmetische
Gegenstände sein.

Erfolgskategorien:

-   Fitness.
-   Kraft und Muskelentwicklung.
-   Ausdauer und Bewegung.
-   Schlaf und Regeneration.
-   Abenteuer und Erkundung.
-   Monster und Bosse.
-   Haustiere.
-   Gilde und Beziehungen.
-   Stadtentwicklung.
-   Sammlungen.

Erfolge können mehrere Stufen haben, beispielsweise Bronze, Silber,
Gold, Platin und Diamant. Geheime Erfolge und persönliche
Herausforderungen sind möglich.

Erfolgsziele müssen gesundheitsorientiert und individuell skalierbar
sein. Keine Erfolge für riskantes Übertraining, extreme Gewichtsabnahme
oder das Ignorieren von Erholung.

# 18. Gildensystem

Der Spieler tritt einer bestehenden Gilde bei. Er gründet nicht selbst
die Gilde.

Die Gilde ist eine lokal simulierte, lebendige Gemeinschaft mit:

-   NPC-Mitgliedern.
-   Freunden und Rivalen.
-   Gruppen und Abenteuern.
-   Gildenrang.
-   Gildenmissionen.
-   Händlern.
-   Gildengebäude.
-   Veranstaltungen.

Vorgesehene Rangnamen:

-   Anfänger.
-   Bronze.
-   Silber.
-   Gold.
-   Platin.
-   Diamant.
-   Meister.
-   Legende.

NPC-Gildenmitglieder haben Klassen, Persönlichkeiten, Hintergründe und
Ziele. Gruppen können lokal simulierte Missionen unternehmen und
zurückkehren.

Ereignisse:

-   Monsterjagden.
-   Wettbewerbe.
-   Rangprüfungen.
-   Festtage.
-   Vermisste Abenteurer.
-   Rivalisierende Gilden.

Das System ist offline und lokal. Es gibt keinen Multiplayer-Server und
keine echten Online-Gildenmitglieder.

# 19. Geschichte und Weltaufbau

Die Welt wächst mit dem Spieler. Die Hauptgeschichte wird mit optionalen
Nebenhandlungen kombiniert.

Grundidee der Hauptgeschichte:

-   Eine unbekannte Bedrohung breitet sich aus.
-   Alte Ruinen und vergessene Königreiche enthalten Hinweise.
-   Der Spieler besitzt eine besondere Verbindung zu den Ereignissen.
-   Neue Regionen werden schrittweise zugänglich.
-   Die Geschichte führt zu einer abschließenden großen Herausforderung.

Zusätzliche Inhalte:

-   Persönliche Geschichten wichtiger NPCs.
-   Gildenabenteuer.
-   Geheimnisse und Mysterien.
-   Entscheidungen mit Auswirkungen auf Beziehungen und Quests.
-   Dungeons, Bosse und regionale Handlungsstränge.

Die genaue Geschichte wird in einem eigenen Story-Dokument
ausgearbeitet, sobald die technische Grundstruktur steht.

# 20. Benutzeroberfläche und Bedienung

Die Oberfläche verbindet eine dunkle Anime-Fantasy-Ästhetik mit klarer
Lesbarkeit.

Grundsätze:

-   Mobile-first.
-   Große, gut erreichbare Touch-Flächen.
-   Lesbare Schriftgrößen.
-   Klare Trennung von Fitness- und RPG-Funktionen.
-   Kurze Wege zu Training, Ernährung, Schlaf und Körperdaten.
-   3D-Welt nicht auf Kosten der schnellen Fitness-Erfassung.
-   Einstellungen für Sound, Grafikqualität und Steuerung.

Die bestehende Navigation kann als Ausgangspunkt dienen und bei Bedarf
erweitert werden. Die Fitnessfunktionen sollen jederzeit schnell
erreichbar bleiben.

# 21. Benachrichtigungen und Erinnerungen

Gewünscht sind Erinnerungen für Schlafenszeit, Aufstehen und ausgewählte
Mentorhinweise.

Technische Einschränkung: iOS-PWAs haben Einschränkungen bei
Hintergrundausführung und Benachrichtigungen. Zuverlässige, frei
planbare Hintergrundbenachrichtigungen dürfen für die erste Version
nicht versprochen werden.

Zunächst:

-   Hinweise innerhalb der App.
-   Erinnerungsübersicht beim Öffnen.
-   Optionale Prüfung späterer iOS-PWA-Möglichkeiten.

Eine echte native iOS-App mit erweiterten lokalen Benachrichtigungen
wäre ein separates späteres Vorhaben.

# 22. Grafik- und Performance-Anforderungen

Die gewünschte Optik ist detailreicher Anime-3D-Stil. Die Leistung auf
dem iPhone ist dabei eine zentrale technische Grenze.

Notwendige Maßnahmen:

-   Regionen einzeln laden.
-   Polygonbudgets pro Modell.
-   Level of Detail (LOD).
-   Komprimierte Texturen und Modelle.
-   Sichtbarkeitsprüfung und Culling.
-   Schatten selektiv einsetzen.
-   Wiederverwendung einfacher NPC-Modelle.
-   Begrenzung gleichzeitig aktiver Effekte.
-   Auflösung und Effekte an die Geräteleistung anpassen.
-   3D-Szene bei Bedarf pausieren, wenn sie nicht sichtbar ist.

Hochwertige Charaktermodelle, Rigging, Morph Targets, Animationen und
große detailreiche Umgebungen sind ein erheblicher Produktionsaufwand.
Die Entwicklung beginnt deshalb mit einfachen Platzhaltern und wird
schrittweise verfeinert.

# 23. Datenschutz und Sicherheit

-   Private Fitness-, Ernährungs- und Körperdaten bleiben lokal.
-   Fotos bleiben lokal.
-   Keine privaten Spielstände in das öffentliche GitHub-Repository
    hochladen.
-   Keine Passwörter, Tokens oder geheimen Schlüssel in den Quellcode
    schreiben.
-   Backup-Dateien sind private Nutzerdaten und dürfen nicht ins
    Repository gelangen.
-   Vor Updates und größeren Datenbankänderungen Backups erstellen.
-   Datenexport und -import müssen verständlich und zuverlässig sein.

Da das GitHub-Repository öffentlich ist, können Quellcode und dort
abgelegte Assets von anderen eingesehen werden. Es dürfen dort
ausschließlich App-Dateien und öffentliche Spielressourcen liegen, keine
persönlichen Daten.

# 24. Bekannte Grenzen und bewusste Nicht-Ziele

Nicht Bestandteil der ersten Version:

-   Kein Online-Multiplayer.
-   Keine geräteübergreifende Cloud-Synchronisierung.
-   Keine kostenpflichtigen APIs.
-   Keine unbegrenzt natürliche KI-Konversation.
-   Keine automatische medizinische Körperanalyse.
-   Keine garantierte Hintergrundbenachrichtigung unter iOS PWA.
-   Keine sofortige Umsetzung einer vollständigen AAA-Spielwelt.

Diese Funktionen können später neu bewertet werden, sind aber keine
Voraussetzung für eine nützliche und funktionsfähige App.

# 25. Erste konkrete Umsetzungsschritte

Die nächste Arbeitsrunde sollte in dieser Reihenfolge erfolgen:

1.  Bestehende GitHub-Dateien und den aktuellen Stand sichern.
2.  Vorhandenes `index.html` und die zugehörigen Dateien prüfen.
3.  Datenmodell und IndexedDB-Migration planen.
4.  Backup-Export und -Import implementieren.
5.  Fitness-Dashboard und Trainingsprotokoll zuverlässig machen.
6.  Ernährungstagebuch und Körperdaten ergänzen.
7.  Merlin-Regelwerk und Berichte aufbauen.
8.  Erst danach die erste Three.js-Testszene integrieren.

**Wichtig:** Bestehende Funktionen und Daten werden nicht ohne Sicherung
überschrieben. Änderungen sollen schrittweise und überprüfbar erfolgen.

------------------------------------------------------------------------

# Anhang A -- Bereits festgelegte Nutzerentscheidungen

  -----------------------------------------------------------------------
  Bereich                             Festlegung
  ----------------------------------- -----------------------------------
  Projektname                         Level Up Life

  Ziel                                Private Fitness-App mit
                                      Anime-RPG-Ebene

  Kostenmodell                        Kostenlos, keine Werbung, keine
                                      Abos, keine Käufe

  Hosting                             GitHub Pages

  Datenhaltung                        Lokal auf dem iPhone

  Welt                                3D-Spielwelt

  Kamera                              Frei drehbar und zoombar

  Bewegung                            Virtueller Joystick

  Grafik                              Detailreicher Anime-3D-Stil

  Regionen                            Mehrere getrennte, freischaltbare
                                      Gebiete

  NPCs                                Spielerinteraktion und
                                      eigenständige Annäherung

  Kampf                               Echtzeit-Actionkampf

  Kampfdetails                        Combos, Luftangriffe, Finisher,
                                      Waffenwechsel, Parieren, Ausweichen

  Waffen/Magie                        Kombination

  Fähigkeiten                         Skilltree plus seltene
                                      Freischaltungen

  Haustiere                           Drei gleichzeitig aktive Begleiter

  Haustierkampf                       Automatisch

  Haustiere außerhalb des Kampfes     Ja, sie begleiten und verhalten
                                      sich lebendig

  Merlin                              Universeller Mentor für Fitness und
                                      Spielwelt

  Haus                                Fortschrittsstufen plus freie
                                      Einrichtung

  Stadt                               Hybrid aus Freischaltung und freier
                                      Gestaltung

  Ressourcen                          Gold und Materialien

  Gilde                               Beitritt zu bestehender, lokal
                                      simulierter Gilde

  Weltentwicklung                     Wachsende Welt mit freischaltbaren
                                      Regionen

  Geschichte                          Hauptgeschichte plus
                                      Nebenhandlungen

  Dialoge                             Feste Auswahl plus begrenzte freie
                                      Texteingabe

  Erfolge                             Umfangreiches mehrstufiges System

  Rangsystem                          Gesamtrang plus Bereichsränge

  Ernährung                           Umfangreiches System mit Analysen
                                      und Merlin

  Ernährungserfassung                 Suche, eigene Lebensmittel und
                                      gespeicherte Mahlzeiten

  Trainingsplan                       Nutzer legt Trainingstage und
                                      Inhalte selbst fest

  Trainingsprotokoll                  Professionell mit Sätzen,
                                      Wiederholungen, Gewichten und
                                      Statistiken

  Körperentwicklung                   Gewicht, Umfänge, Fotos und
                                      Vergleiche

  Dashboard                           Kombination aus Fitness-Dashboard
                                      und RPG-Status

  Charakterentwicklung                Reale Entwicklung plus fantastische
                                      Meilensteine

  Steuerung                           Joystick, freie Kamera, Sprint,
                                      Springen und Ausweichen
  -----------------------------------------------------------------------

# Anhang B -- Noch nicht numerisch festgelegte Balancing-Werte

Diese Werte werden nicht durch Annahmen festgeschrieben. Sie werden bei
Implementierung und Tests kalibriert:

-   XP-Belohnungen für einzelne Fitnessaktionen.
-   Goldbelohnungen und Preisniveau.
-   Rangschwellen und Gewichtung des Gesamtrangs.
-   Trainings- und Erholungsmetriken.
-   Ernährungsziel-Berechnung.
-   Skillkosten und Fähigkeitsbalance.
-   Gegnerwerte und Boss-Schwierigkeit.
-   Haustier-Erfahrung und Evolutionsbedingungen.
-   Stadt- und Hauskosten.
-   Häufigkeit von Materialien und Beute.

Alle Belohnungsregeln müssen gesundheitsorientiert, nachvollziehbar und
anpassbar sein.

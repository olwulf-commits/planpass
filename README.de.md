> [!NOTE]
> **Sprache / Language:** Dies ist die deutsche Beschreibung. Die englische Fassung steht in **[README.md](README.md)** | **[QuellPass-Werkzeugreihe](https://olwulf-commits.github.io/)**

# PlanPass — Erst klären, dann loslegen (QuellPass-Werkzeugreihe · v1.1.3)

Viele Vorhaben stocken nicht erst bei der Umsetzung, sondern bereits beim ersten Schritt. Eine Angabe fehlt, eine unausgesprochene Annahme trägt im Alltag nicht, oder mittendrin fällt auf, dass zwei Teile gar nicht zusammenpassen. Wer mit KI arbeitet, merkt das oft erst, wenn bereits ganze Entwürfe, Texte oder Dateien auf dem Tisch liegen.

Genau davor setzt PlanPass an. Bevor die KI schreibt oder umbaut, sammelt ihr gemeinsam, was bereits vorliegt, was noch fehlt, welche Fragen offen sind und wie die Teile ineinandergreifen. Das hilft bei der Projektplanung, bei Websites, Texten und Code ebenso wie bei ganz normalen Alltagsentscheidungen.

## Zwei Abläufe für Vorbereitung und Prüfung

Du startest PlanPass direkt im Chat — entweder per Befehl (`/planpass` oder `/planpass-check`) oder einfach in normaler Sprache.

### Vor dem Start mit `/planpass`

Am Anfang steht meist nur eine Idee, eine Aufgabe oder loses Material. Bei kleinen, klaren Einzelaufgaben hält PlanPass den Weg bewusst kurz: Es nennt Ziel, riskanteste Annahme und nächsten Schritt in wenigen Zeilen und wartet auf dein Go.

Bei größeren Vorhaben mit mehreren Schritten oder offenen Fragen arbeitet `/planpass` 7 klare Schritte der Reihe nach ab (vom Zusammensuchen über Annahmen, Teilpaket-Plan und 4-Fragen-Check bis zum Nebenplan und Stopp vor dem Start):

1. **Zusammensuchen & Ziele/Tabus zuerst klären (Schritt 1):** Was liegt an Informationen, Dateien und Quellen bereits vor, was fehlt noch, und was genau wurde gewünscht — und ausdrücklich verboten? Fehlen bei einem größeren Vorhaben klare Ziele, Teilziele oder Tabus, klärt PlanPass sie vorab mit wenigen kurzen Fragen, bevor es weitergeht.
2. **3–5 stille Annahmen aufdecken (Schritt 2):** Was muss wahr sein, damit der Plan trägt? Statt langer Listen nennt PlanPass nur die drei bis fünf kritischen Annahmen, an denen das Vorhaben scheitern könnte — oder weniger, wenn es weniger sind.
3. **In fester Reihenfolge klären (Schritt 3):** Zuerst sieht die KI selbst im vorhandenen Material nach. Danach stellt sie dir konkrete Fragen zu Punkten, die nur ein Mensch entscheiden kann. Erst als dritter Schritt sucht sie kurz und gezielt über die Suchfunktion deiner KI-Plattform, sofern äußere Fakten nötig sind. Alles Unklare bleibt sichtbar als Risiko stehen.
4. **In kleine Teilpakete teilen, gegen Wunsch-/Verbotsliste vorprüfen, Nebenbefunde abtrennen & auf Go warten (Schritte 4–7):** Größere Gesamtaufträge werden selbstständig in kleine, nacheinander prüfbare Teilpakete (Fertig-vor-Weiter) zerlegt. PlanPass prüft jeden Punkt hart gegen deine ursprüngliche Wunsch- und Verbotsliste (keine Selbstbestätigung), trennt themenfremde Ideen in einen Nebenplan ab, beginnt die Antwort ganz oben mit einer kompakten Status-Tabelle und setzt erst nach deinem ausdrücklichen Go etwas um.

Themenfremde Ideen wandern nicht in den Hauptplan, sondern in einen eigenen Nebenplan. Als feste Arbeitsregel im Skill gilt außerdem: Umgesetzt wird erst nach deinem ausdrücklichen Go.

### Am fertigen Entwurf mit `/planpass-check`

Liegt bereits ein Plan, ein Text, ein Entwurf, Code oder eine Entscheidung vor, prüft `/planpass-check` das echte Ergebnis Punkt für Punkt gegen eine kurze **Wunsch- und Verbotsliste** aus deinen Original-Worten — niemals als bloße Selbstbestätigung der eigenen KI-Arbeit. Fehlt dieser Auftrag im Chat, sucht der Skill zuerst im Gespräch und im Material danach oder fragt dich direkt.

Jede der vier Grundfragen beantwortet der 4-Fragen-Check am Original mit konkreter Fundstelle; Unbelegtes bleibt offen:

1. Ist das Ziel erreicht? Diese Oberfrage steht ganz oben. Was wurde ursprünglich gewollt, was liegt jetzt vor, was fehlt oder wurde anders verstanden?
2. Wie funktioniert es? In einfachen Worten erklärt: Wie arbeitet oder wirkt das Ergebnis, wo hakt der Ablauf, und was passiert bei Abweichungen?
3. Geht es darüber hinaus? Was kam ungefragt dazu — hilft es dem Ziel, stört es, oder gehört es in einen Nebenplan?
4. Was ist betroffen? Dateien, Seiten, Inhalte, Menschen, Kosten, Zeit und Abläufe — was wurde noch nicht bedacht?

Die Antwort beginnt sofort in Zeile 1 mit einer kompakten Status-Tabelle (`[STOPP] NICHT ERREICHT`, `[PRÜFEN] TEILWEISE ERREICHT / OFFEN` oder `[OK] ERREICHT`, ohne Emojis oder HTML), gefolgt von vier knappen Blöcken und konkreten Korrekturvorschlägen ohne eigenmächtige Änderungen. Auch hier prüft die KI bis zu fünf kritische stille Annahmen in derselben Klär-Reihenfolge und listet wichtige Beobachtungen außerhalb der vier Fragen getrennt unter Nebenbefunden auf.

Themennahe Nebenbefunde bleiben direkt im Bericht, damit du sie sofort oder am Schluss einbeziehen kannst. In beiden Abläufen landen themenfremde Nebenbefunde dagegen in einem eigenständigen Nebenplan: ein kompakter Textblock mit Kurz-Kontext, Fundstellen und nächsten Schritten, den du direkt in einen frischen Chat übernehmen kannst.

### Optionaler Gegenleser `planpass-reader`

Zusätzlich gehört der streng lesende Gegenleser `planpass-reader` zum Plugin. Er hat keinen eigenen Befehl; wenn deine KI-Umgebung getrennte Unteragenten unterstützt, bittest du einfach im Chat um diesen zweiten Blick (etwa „lass planpass-reader gegenlesen“). Er prüft deinen Plan oder Entwurf ohne Schreibrechte und ohne Webzugriff anhand deines Auftrags, nutzt standardmäßig dein aktives Modell und übernimmt auf Wunsch auch ein bestimmtes anderes Modell, das du ihm vorgibst.

## Was PlanPass liest, sucht und schreibt

- Lesen: Beide Abläufe lesen nur das Material und die Dateien, die du bereitstellst; Zugangsdaten, private Schlüssel und Geheimnis-Ordner bleiben tabu.
- Optionale Websuche: In Schritt 3 darf die KI bei äußeren Fakten kurz über die Suchfunktion deiner KI-Plattform suchen — niemals mit vertraulichen Inhalten.
- Optionales Schreiben: Während der Planungs- und Prüfphase ändert oder löscht PlanPass keine Projektdateien von sich aus. Eine lokale Datei schreibt die KI in dieser Phase nur, wenn du einen Nebenplan ausdrücklich an einem gewünschten Ort speichern oder vorgeschlagene Korrekturen nach `/planpass-check` anwenden lässt; die eigentliche Umsetzung startet erst nach deinem Go.

## Vier Werkzeuge für verschiedene Phasen (QuellPass-Werkzeugreihe)

PlanPass ist Teil der frei zugänglichen Open-Source-Familie **QuellPass** von Olaf Wulf ([https://olwulf-commits.github.io/](https://olwulf-commits.github.io/)), bei der jedes Werkzeug eine eigene Aufgabe übernimmt:

- PlanPass (dieses Repository) klärt Vorhaben vor dem Start und bietet mit `/planpass-check` eine schnelle 4-Fragen-Prüfung für jeden Entwurf.
- [QuellPass](https://github.com/olwulf-commits/quellpass) übernimmt, sobald harte Fakten, Zahlen oder Studien eine tiefe, unabhängige Originalquellen-Prüfung mit eigener Belegakte brauchen.
- [TextPass](https://github.com/olwulf-commits/textpass) arbeitet deutsche Texte in sieben Schritten klar und lesbar aus und prüft sie auf KI-Floskeln.
- [Cross-Checking](https://github.com/olwulf-commits/cross-checking) kommt zum Zug, wenn ein größeres Ergebnis wie eine Website, Code oder ein umfangreicher Plan nicht nur durch einen einzelnen Gegenleser, sondern unabhängig über zwei oder vier getrennte Prüfspuren abgenommen werden soll.

## Plattformen und Einstieg

Das Repository enthält zwei fertige Plattform-Varianten mit demselben Kernablauf (beide mit `/planpass`, `/planpass-check` und `planpass-reader`):

- Claude Code, Cowork und Claude-Apps: Das fertige Plugin liegt unter `claude/plugins/planpass/` mit der Katalogdatei `.claude-plugin/marketplace.json`. Die Anweisungen sind für das internationale Verzeichnis auf Englisch geschrieben; das Plugin antwortet aber automatisch in deiner Sprache. Sobald das Plugin im Claude-Verzeichnis freigegeben ist, lässt es sich dort mit einem Klick hinzufügen; bis dahin kannst du das Repository direkt als eigene Plugin-Quelle in Claude Code einbinden.
- Google Antigravity: Die deutsche Ausgabe liegt unter `plugins/planpass/` (für die lokale Nutzung im Ordner `~/.gemini/config/plugins/planpass/`) und antwortet ebenfalls in der Sprache deiner Anfrage.

### In 3 einfachen Schritten selbst in anderen KIs nutzen (Cursor, Codex, Grok & mehr)

Dieses Repository pflegt fertige Pakete für **Google Antigravity** und **Claude**. Weil alle Anleitungen einfache Markdown-Textdateien sind, kannst du PlanPass in drei kurzen Schritten selbst in jede andere KI übernehmen:

1. **Textdateien holen:** Lade das Repository herunter und öffne `plugins/planpass/skills/` (Deutsch) oder `claude/plugins/planpass/skills/` (Englisch) — sowohl `/planpass` als auch `/planpass-check` stehen als einfache `SKILL.md`-Dateien ohne Fremd-Abhängigkeiten bereit.
2. **Als Regeln oder Prompts einfügen:** Kopiere die gewünschte `SKILL.md` (und optional `agents/planpass-reader.md`, falls deine KI Unteragenten kennt) als Projektregeln, Custom Instructions oder Prompt in deine KI (z. B. Cursor, OpenAI Codex oder Grok).
3. **Freigabe-Stopp beibehalten und starten:** Gib Ziel und Material vor und lass PlanPass zuerst Wunsch-/Verbotsliste, stille Annahmen und kleine Teilpakete klären, bevor irgendetwas geändert wird.

Sobald PlanPass eingerichtet ist, reicht zum Ausprobieren ein normaler Satz im Chat, etwa: „Klär mein Vorhaben mit PlanPass, bevor wir anfangen.“

## Datenschutz und Lizenz

PlanPass läuft ohne eigene Server, Datenbank oder Tracking. Eine optionale Websuche in Schritt 3 nutzt ausschließlich deine jeweilige KI-Plattform. Ausführliche Hinweise stehen in [PRIVACY.md](PRIVACY.md) und unter [https://olwulf-commits.github.io/datenschutz.html](https://olwulf-commits.github.io/datenschutz.html). Das gesamte Repository steht unter der MIT License ([LICENSE](LICENSE)).

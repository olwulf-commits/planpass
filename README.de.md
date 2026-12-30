> [!NOTE]
> **Sprache / Language:** Dies ist die deutsche Beschreibung. Die englische Fassung steht in **[README.md](README.md)**.

# PlanPass — Erst klären, dann loslegen

Viele Vorhaben stocken nicht erst bei der Umsetzung, sondern bereits beim ersten Schritt. Irgendwo fehlt eine Angabe, eine unausgesprochene Annahme trägt im Alltag nicht, oder mittendrin fällt auf, dass zwei Teile gar nicht zusammenpassen. Gerade in der Arbeit mit KI merkt man das oft erst, wenn bereits ganze Entwürfe, Texte oder Dateien auf dem Tisch liegen.

Genau davor setzt PlanPass an. Bevor irgendetwas geschrieben oder umgebaut wird, klärst du zusammen mit der KI in Ruhe, was bereits vorliegt, was noch fehlt, welche Fragen offen sind und wie die Teile ineinandergreifen. Das hilft bei Texten, Websites und Code ebenso wie bei ganz normalen Alltagsentscheidungen. Kleines bleibt dabei klein: Ziel, riskanteste Annahme, nächster Schritt.

## Zwei Werkzeuge in einem Paket

Im Paket stecken zwei schlanke Abläufe, die du je nach Ausgangslage direkt im Chat startest — entweder per Befehl (`/planpass` oder `/planpass-check`) oder einfach in normaler Sprache.

### Vor dem Start mit `/planpass`

Am Anfang steht meist nur eine Idee, eine Aufgabe oder loses Material. PlanPass ordnet das Vorhaben in vier klaren Schritten, bevor die eigentliche Arbeit beginnt:

1. Zusammensuchen: Was liegt an Infos, Dateien und Quellen bereits vor, was fehlt noch, und welche Wege bieten sich an?
2. Kritische Annahmen aufdecken: Was muss wahr sein, damit das Vorhaben klappt? Statt endloser Listen nennt PlanPass nur die drei bis fünf stillen Annahmen, an denen das Ganze wirklich scheitern könnte, oder weniger, wenn es weniger sind.
3. In fester Reihenfolge klären: Zuerst sieht die KI selbst im vorhandenen Material nach. Danach stellt sie dir konkrete Fragen zu Punkten, die nur ein Mensch entscheiden kann. Erst als dritter Schritt folgt eine kurze, gezielte Suche im Internet oder in Quellen — über die Suchfunktion deiner jeweiligen KI-Plattform (fehlt ein Webzugriff, bleibt der Punkt sichtbar offen). Was danach unklar bleibt, wird nicht weggeglättet, sondern steht offen als Risiko im Plan.
4. Plan bauen und direkt prüfen: Erst auf diesem geklärten Boden entsteht der fertige Plan in einfachen Worten. Direkt im Anschluss prüft PlanPass den eigenen Entwurf an den vier Grundfragen aus dem nächsten Abschnitt und bessert Mängel aus, bevor du ihn siehst. Als feste Arbeitsregel im Skill gilt dabei: Umgesetzt wird erst nach deinem ausdrücklichen Go.

### Am fertigen Entwurf mit `/planpass-check`

Liegt bereits ein Plan, ein Text, ein Entwurf, Code oder eine Entscheidung vor, prüft `/planpass-check` das Ergebnis direkt gegen deinen ursprünglichen Auftrag (also gegen das vorliegende Material oder deine Ausgangsfrage) und nennt zu jeder Antwort die konkrete Stelle:

1. Ist das Ziel erreicht? Was wurde ursprünglich gewollt, was liegt jetzt vor, was fehlt oder wurde anders verstanden?
2. Wie funktioniert es? In einfachen Worten erklärt: Wie arbeitet oder wirkt das Ergebnis, wo hakt der Ablauf, und was passiert bei Abweichungen?
3. Geht es darüber hinaus? Was kam ungefragt dazu — hilft es dem Ziel, stört es, oder gehört es in einen Nebenplan?
4. Was ist betroffen? Dateien, Seiten, Inhalte, Menschen, Kosten, Zeit und Abläufe — was wurde noch nicht bedacht?

Auch in diesem Schnellcheck prüft die KI die drei bis fünf kritischen stillen Annahmen in derselben Klär-Reihenfolge und listet wichtige Beobachtungen außerhalb der vier Fragen getrennt unter Nebenbefunden auf. Themenfremde Ideen landen nicht im Hauptplan, sondern als eigenständiger Nebenplan — ein kompakter Block mit Kurz-Kontext, Fundstellen und nächsten Schritten, den du direkt in einen frischen Chat übernehmen oder lokal in deinem Plan-Ordner ablegen kannst.

Optional bringt das Paket den streng lesenden Gegenleser `planpass-reader` mit. Wenn deine KI-Umgebung getrennte Unteragenten unterstützt und du einen zweiten, getrennten Blick auf deinen Plan oder Entwurf möchtest, liest er das Material ohne Schreibrechte gegen den Auftrag. Standardmäßig übernimmt er dein aktives Modell; nennst du ausdrücklich ein anderes Modell, richtet er sich danach.

## Einordnung in die offene Werkzeug-Familie

Alle vier frei zugänglichen Open-Source-Werkzeuge von Olaf Wulf greifen an einer anderen Stelle im Arbeitsablauf:

- PlanPass (dieses Repository) klärt Vorhaben vor dem Start und bietet mit `/planpass-check` eine schnelle Prüfung für jeden Entwurf.
- [QuellPass](https://github.com/olwulf-commits/quellpass) übernimmt, sobald harte Fakten, Zahlen oder Studien eine tiefe, unabhängige Originalquellen-Prüfung mit eigener Belegakte brauchen.
- [TextPass](https://github.com/olwulf-commits/textpass) arbeitet deutsche Texte in sieben Schritten klar und lesbar aus und prüft sie auf KI-Floskeln.
- [Cross-Checking](https://github.com/olwulf-commits/cross-checking) kommt ins Spiel, wenn ein größeres Ergebnis (etwa eine Website, Code oder ein umfangreicher Plan) unabhängig mit zwei oder vier getrennten Prüfspuren abgenommen werden soll.

## Plattformen und Einstieg

Das Repository enthält zwei Pakete mit demselben Kernablauf — beide mit `/planpass`, `/planpass-check` und dem optionalen Gegenleser `planpass-reader`:

- Für Claude Code, Cowork und die Claude-Apps liegt das fertige Plugin unter `claude/plugins/planpass/` samt Katalogdatei `.claude-plugin/marketplace.json`. Die Anweisungen sind auf Englisch verfasst, antworten aber automatisch in deiner Sprache. Nach einer Aufnahme im Claude-Plugin-Verzeichnis lässt es sich dort direkt per Klick hinzufügen; eine offizielle Listung wird erst nach bestätigter Freigabe behauptet.
- Für Google Antigravity liegt die deutsche Fassung unter `plugins/planpass/` (kopiert in `~/.gemini/config/plugins/planpass/`).

Auch in anderen KI-Werkzeugen lassen sich die Skill-Dateien direkt laden und nutzen. Zum Ausprobieren reicht ein normaler Satz wie „Klär mein Vorhaben mit PlanPass, bevor wir anfangen.“

## Datenschutz und Lizenz

PlanPass läuft ohne eigene Server, Datenbank oder Tracking. Eine optionale Websuche in Schritt 3 läuft ausschließlich über deine jeweilige KI-Plattform. Ausführliche Angaben stehen in [PRIVACY.md](PRIVACY.md) und auf [olwulf-commits.github.io](https://olwulf-commits.github.io/). Das gesamte Repository steht unter der MIT License ([LICENSE](LICENSE)).

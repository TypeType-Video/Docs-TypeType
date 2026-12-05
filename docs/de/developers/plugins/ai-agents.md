# Mit einem KI-Agenten

Die Plugin-Vorlage ist so gebaut, dass ein Coding-Agent sie gemeinsam mit Ihnen in ein funktionierendes Plugin
verwandeln kann. Sie trägt die Regeln, das Protokoll und die Prüfungen in zwei Dateien, die Agenten von selbst lesen:

| Datei | Gelesen von |
| --- | --- |
| `AGENTS.md` | Agenten, die der `AGENTS.md`-Konvention folgen |
| `.claude/skills/typetype-plugin/SKILL.md` | Claude Code, als Skill `typetype-plugin` |

Beide enthalten dieselbe Anleitung: die Regeln, die nie optional sind, den Aufbau des Repositorys, das Manifest, jede
Funktion und ihre Typen, die Fehlercodes, wie man die Seite über den Host aufruft, die auszuführenden Prüfungen und wie
man veröffentlicht.

## So arbeiten Sie damit {#workflow}

1. Erstellen Sie Ihr Repository aus
   [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template) und öffnen Sie es mit Ihrem
   Agenten.
2. Sagen Sie ihm, welche Seite unterstützt werden soll und was Sie wollen: Suche, Videos, Kanäle, Kommentare, Trends.
   Verweisen Sie auf die öffentliche API-Dokumentation der Seite, falls es eine gibt.
3. Lassen Sie ihn `src/` und das Manifest ändern und bitten Sie ihn, jede Prüfung der Anleitung auszuführen. Er muss
   `typetype-plugin test` und je ein `typetype-plugin run` pro Fähigkeit gegen die echte Seite ausführen, bevor er die
   Arbeit für fertig erklärt.
4. Lesen Sie das Ergebnis selbst: die Hosts im Manifest und was `typetype-plugin validate` zeigt. Der Admin gibt genau
   diese Liste frei.

## Was Ihre Aufgabe bleibt {#your-job}

- **Erlaubnis.** Schreiben Sie ein Plugin nur für eine Seite, deren Bedingungen es erlauben, und nie eines, das eine
  Paywall oder eine Kontoregel umgeht. Der Index lehnt solche ab.
- **Hosts.** Verlangen Sie so wenige Hosts wie der Dienst braucht. Ein Agent erweitert die Liste vielleicht, um einen
  Fehler loszuwerden; lehnen Sie das ab.
- **Geheimnisse.** Ein Plugin hat keine eigenen Geheimnisse. API-Schlüssel sind Einstellungen, die der Admin einträgt,
  nie ein Wert im Code.
- **Prüfung.** Sie veröffentlichen das Plugin unter Ihrem Namen. Lesen Sie den Code, bevor Sie ein Release taggen.

Das Protokoll, mit dem der Agent arbeitet, ist das, was der Server prüft: Im Zweifel kann er die Referenz mit
`typetype-plugin protocol` ausgeben.

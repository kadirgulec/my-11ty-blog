---
title: "KI-gestützte Entwicklung: Der Agent schreibt, ich bleibe verantwortlich"
urlSlug: ki-gestuetzte-entwicklung
date: 2026-03-01
updated: 2026-12-21
docLang: de
image: /assets/images/posts/ai-assisted-engineering.jpg
imageAlt: "Aufgerissenes Packpapier gibt die Tasten A und I einer Laptop-Tastatur frei"
description: "Vibe Coding reicht für Wochenendprojekte. Im Job arbeite ich anders mit einem KI-Agenten: Er schreibt, ich entscheide und prüfe, und er muss Belege liefern."
tags:
  - post
  - featured
  - AI
  - Productivity
  - Future
draft: false
---

Andrej Karpathy hat den Begriff „Vibe Coding" im [Februar 2025 in einem Post](https://x.com/karpathy/status/1886192184808149383) geprägt: Man gibt sich ganz den Vibes hin („fully give in to the vibes") und vergisst, dass es den Code überhaupt gibt („forget that the code even exists"). Im selben Post schrieb er, für Wochenendprojekte zum Wegwerfen sei das „not too bad".

Dem letzten Teil stimme ich zu. Bei einem Wochenendprojekt ist egal, wie der Code aussieht. Im Job nicht. Ich betreue WordPress-Seiten und arbeite an Laravel-Anwendungen, und wenn etwas kaputtgeht, trifft es einen Kunden.

Trotzdem nutze ich jeden Tag einen KI-Agenten zum Programmieren, Claude Code. Er schreibt den Großteil meines Codes und viele meiner Texte. Aber ich arbeite anders mit ihm.

## Nicht jeder KI-gestützte Code ist Vibe Coding

Simon Willison [zieht die Grenze klar](https://simonwillison.net/2025/Mar/19/vibe-coding/): Vibe Coding heißt, Software mit einem LLM zu bauen, ohne den Code zu prüfen, den es schreibt („without reviewing the code it writes"). Seine goldene Regel für Produktionscode:

> "I won't commit any code to my repository if I couldn't explain exactly what it does to somebody else."

Genau das ist für mich der Unterschied. Der Agent schreibt. Ich entscheide, was gebaut wird, ich prüfe das Ergebnis, und ich bleibe dafür verantwortlich.

Ohne Review geht es nicht. Im Dezember 2025 hat [CodeRabbit 470 Open-Source-Pull-Requests verglichen](https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report): Die mit KI geschriebenen hatten rund 1,7-mal so viele Probleme wie die rein von Menschen geschriebenen (10,83 gegenüber 6,45 pro Pull Request), darunter mehr Logik-, Sicherheits- und Performance-Probleme. CodeRabbit verkauft selbst KI-Code-Reviews, hat also ein Interesse an diesem Ergebnis, und 470 Pull Requests sind eine kleine Stichprobe. Aber es zeigt, warum „läuft" nicht dasselbe ist wie „stimmt".

## Meine Regeln für den Agenten

Claude Code lädt zu Beginn jeder Sitzung [Anweisungsdateien](https://code.claude.com/docs/en/memory). Dort liegen meine eigenen Regeln, eine Datei pro Regel, eingebunden in jedes Projekt:

```markdown
# Global rules

@rules/questions-before-changes.md
@rules/minimal-changes.md
@rules/verify-claims.md
@rules/context7-availability.md
@rules/explain-changes.md
```

Die meisten gibt es, weil der Agent vorher etwas falsch gemacht hat:

1. **Eine Frage ist keine Freigabe.** Wenn ich frage „Warum passiert das?" oder „Können wir X einbauen?", erklärt der Agent und macht Vorschläge. Code ändert er erst, wenn ich mich entschieden habe.
2. **Nur ändern, was verlangt wurde.** Ich habe ihn einmal gebeten, den Punkt am Ende eines Satzes zu löschen. Er hat den ganzen Satz gelöscht. Seitdem macht er genau die verlangte Änderung und nennt andere Ideen in einer Zeile.
3. **Erst prüfen, dann behaupten.** Eine Tatsache kommt erst in eine Commit-Message, eine E-Mail oder eine Notiz, wenn sie in der echten Quelle geprüft wurde, und der Agent muss sagen, *wie* er geprüft hat. Diese Regel stammt von einer Commit-Message, laut der eine Funktion seit einem bestimmten Datum kaputt war. Die Datenbank zeigte: Auf dem Server hatte sie nie funktioniert.
4. **Aktuelle Doku statt Gedächtnis.** Fakten zu einer Bibliothek oder API kommen aus aktueller Dokumentation über [Context7](https://context7.com), nicht aus den Trainingsdaten. Ist die Doku nicht erreichbar, muss der Agent das sagen, statt still zu raten.
5. **Die Änderung so erklären, dass ich daraus lerne.** Jede Änderung endet mit einer Erklärung für Junior- oder Mid-Level-Entwickler: was sich geändert hat, warum es so gelöst wurde, welches Konzept dahintersteckt und wie man es prüft. Ich will nicht nur das Ergebnis, ich will es verstehen.

## Wiederkehrende Arbeit wird ein Skill

Was ich öfter als ein paar Mal mache, wird ein [Skill](https://code.claude.com/docs/en/skills): eine schriftliche Anleitung mit eigenen Skripten. So laufen meine WordPress-Updates, einschließlich der [Browser-Prüfung vor und nach jedem Update](/de/posts/warum-http-200-nach-einem-wordpress-update-nicht-reicht/). Der Agent geht jedes Mal dieselben Schritte durch, und ich kann jeden davon lesen und ändern.

Die Regeln werden auf dieselbe Weise besser. Jeden Freitag erinnert mich eine Aufgabe an eine Auswertung: Der Agent liest meine Korrekturen aus den letzten Sitzungen und schlägt Änderungen an Regeln und Skills vor, mit meinen eigenen Worten als Beleg. Ich entscheide, was übernommen wird. Drei der fünf Regeln oben sind so entstanden.

## Was ich gelernt habe

- **Der Agent ist schnell, die Verantwortung bleibt bei mir.** Was ich nicht erklären kann, kommt nicht rein.
- **Eine Korrektur einmal aufschreiben.** Eine Korrektur im Chat ist in der nächsten Sitzung weg. Eine Regel wird jedes Mal geladen.
- **Belege verlangen, nicht Selbstsicherheit.** „Geprüft" bedeutet nichts, solange nicht dasteht, wie.
- **Frage und Anweisung sind zwei verschiedene Dinge.** Sie auseinanderzuhalten erspart mir Änderungen, um die ich nie gebeten habe.
- **Den Agenten zum Lernen nutzen, nicht nur zum Abliefern.** Die Erklärungen nach jeder Änderung haben mir mehr beigebracht als der Code allein.

Vibe Coding hat weiter seinen Platz: ein Prototyp, ein Skript, das ich morgen wegwerfe. Bei allem, wovon ein Kunde abhängt, will ich jede Zeile erklären können.

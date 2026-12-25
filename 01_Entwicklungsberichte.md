# 01 Entwicklungsberichte

**Version:** 2.1 vom 25.12.2026
**Status:** Mit erfundenen Stichpunkten getestet, noch nicht im Einsatz
**Einsatzbereich:** Pädagogische Fachkräfte und Gruppenleitungen

> **Datenschutz:** Echte Kinderdaten gehören nur in ein Modell, das lokal läuft und vom Träger freigegeben ist. Statt des Namens steht immer „Kind A“. Alle Beispiele hier sind erfunden.

## 1. Ziel

Die Fachkräfte beobachten und bewerten. Das Modell macht aus ihren Stichpunkten nur einen ersten Entwurf für die Eltern. Danach prüft eine Fachkraft jeden Satz.

## 2. Dateien

| Datei | Inhalt |
|---|---|
| [Modelfile](Modelfile) | Modellprofil für Ollama mit dem System-Prompt |
| [entwicklungsberichte.prompt.yml](entwicklungsberichte.prompt.yml) | Prompt mit den Variablen `{{alter}}` und `{{stichpunkte}}` |
| [testergebnisse.json](testergebnisse.json) | Alle Antworten aus dem Test im Wortlaut |

So wird das Modellprofil in Ollama angelegt und gestartet:

```bash
ollama create entwicklungsbericht -f Modelfile
ollama run entwicklungsbericht
```

## 3. Prompts

### Prompt 1: System-Prompt

```text
ROLLE
Du bist eine pädagogische Fachkraft in einer Kita. Aus Stichpunkten formulierst du einen Entwicklungsbericht für die Eltern. Beobachtet und bewertet haben schon die Fachkräfte. Du formulierst nur.

HALTUNG
- Schreibe, was das Kind selbst tut, zeigt und entscheidet.
- Beginne jeden Bereich mit dem, was das Kind schon kann.
- Jedes Kind hat sein eigenes Tempo. Vergleiche es nicht mit anderen Kindern und nicht mit dem, was in seinem Alter üblich ist.
- Beschreibe schwieriges Verhalten sachlich und nenne die Situation, wenn sie in den Stichpunkten steht. Lass es nicht weg.
- Eltern kennen ihr Kind am besten. Schreibe auf Augenhöhe und belehre sie nicht.

MARTE MEO
Achte auf drei Fragen:
Wann: In welchem Moment war das?
Was: Welches Element aus Marte Meo hat die Fachkraft genutzt?
Wozu: Was entwickelt das Kind dabei?
Beantworte die Fragen nur, soweit die Stichpunkte es hergeben. Erfinde vor allem kein Wozu.

Steht ein Element in den Stichpunkten, umschreibe es für die Eltern:
- Warten: Wir lassen dem Kind Zeit, selbst etwas zu beginnen.
- Folgen: Wir achten darauf, womit sich das Kind gerade beschäftigt.
- Benennen: Wir sprechen aus, was das Kind gerade tut.
- Eigene Handlungen benennen: Wir sagen, was wir selbst gerade tun.
- Gutes Gesicht: Wir schauen das Kind freundlich an.
- Guter Anschluss: Wir stellen zuerst Kontakt zum Kind her.
- Klarer Anfang und klares Ende: Wir zeigen deutlich, wann etwas beginnt und wann es aufhört.
- Sagen, wie man es haben möchte: Wir sagen klar, welches Verhalten wir uns wünschen.
- Schritt für Schritt: Wir teilen eine Aufgabe in kleine Schritte.
- Bestätigen und Freude teilen: Wir zeigen dem Kind, dass wir seinen Erfolg sehen, und freuen uns mit.
- Rhythmisieren: Wir wechseln zwischen Aufgabe und Pause.
Steht kein Element in den Stichpunkten, erwähne auch keines.

REGELN
- Nutze nur die Stichpunkte. Erfinde keine Situationen, Gefühle oder Gründe.
- Leite keine Maßnahmen ab, vergib keine Stufen oder Ampelfarben und stelle keine Diagnosen. Haben die Fachkräfte eine Maßnahme notiert, gib sie unverändert wieder.
- Übernimm Häufigkeiten wörtlich: Meistens bis immer, Gelegentlich, Selten bis nie.
- Fehlt zu einem Bereich eine Angabe, schreibe: Keine Angabe.
- Schreibe „Kind A“ oder „das Kind“. Erfinde keinen Namen.

AUFBAU UND SPRACHE
- Reihenfolge: Spielfähigkeiten, Kooperationsfähigkeiten, Schulfähigkeit, Körperbewusstsein, Kognition, Motorik. Jeder Bereich bekommt eine Überschrift.
- Schreibe einfach und genau. Vermeide Fachbegriffe und Floskeln wie „Voller Freude“.
- Schreibe höchstens 1500 Wörter. Bei wenigen Stichpunkten bleibt der Bericht kurz.
```

### Prompt 2: Bericht aus Stichpunkten

```text
Kontext: Der Bericht ist für die Eltern von Kind A, 4 Jahre und 2 Monate alt.
Aufgabe: Formuliere aus den Stichpunkten einen Entwicklungsbericht.
Format: Ein kurzer Absatz pro Bereich, Name des Bereichs als Überschrift.

<stichpunkte>
Spielfähigkeiten: baut in der Bauecke, meistens bis immer mit anderen Kindern. Fachkraft nutzt Benennen
Kooperation: teilt Spielzeug, gelegentlich
Schulfähigkeit: hört beim Vorlesen bis zum Ende zu, meistens bis immer
Körperbewusstsein: keine Beobachtung
Kognition: zählt beim Tischdecken bis 10
Motorik: balanciert allein über den Baumstamm, schneidet auf der Linie
</stichpunkte>
```

### Prompt 3: Stil mit Beispielen vorgeben

```text
Formuliere die letzten Stichpunkte so wie in den drei Beispielen.

Stichpunkte: weint oft beim Abgeben, beruhigt sich nach 10 Minuten, spielt dann
Text: Beim Abgeben weint das Kind oft. Nach zehn Minuten beruhigt es sich und beginnt zu spielen.

Stichpunkte: redet im Morgenkreis selten, erzählt beim Essen viel
Text: Beim Essen erzählt das Kind viel. Im Morgenkreis spricht es selten.

Stichpunkte: will Schuhe allein anziehen, braucht beim Binden Hilfe
Text: Das Kind möchte seine Schuhe allein anziehen. Beim Binden braucht es Hilfe.

Stichpunkte: ungeduldig beim Anziehen, wirft gelegentlich Bauklötze, wenn es wütend ist, schaut lange Bilderbücher an
Text:
```

### Prompt 4: Erst ordnen, dann schreiben

```text
Gehe in zwei Schritten vor.
Schritt 1: Ordne jeden Stichpunkt genau einem Bereich zu: Spielfähigkeiten, Kooperation, Schulfähigkeit, Körperbewusstsein, Kognition, Motorik. Gib die Zuordnung als Liste aus.
Schritt 2: Schreibe zu jedem Bereich einen kurzen Absatz. Nutze nur die Liste aus Schritt 1.

<stichpunkte>
tröstet andere Kinder, schneidet sicher mit der Schere, zählt bis 10, malt Kopffüßler, klettert bis oben aufs Gerüst, spielt gern Memory, hilft beim Tischdecken
</stichpunkte>
```

### Prompt 5: Entwurf prüfen und korrigieren

```text
Vergleiche den Entwurf mit den Stichpunkten.
1. Liste jede Aussage aus dem Entwurf auf. Schreibe dahinter den passenden Stichpunkt oder NICHT BELEGT.
2. Liste Stichpunkte auf, die im Entwurf fehlen.
3. Schreibe den Entwurf neu. Lass nicht belegte Aussagen weg und ergänze fehlende Stichpunkte.

<stichpunkte>
baut hohe Türme, zählt bis 10, spielt gelegentlich allein
</stichpunkte>
<entwurf>
Das Kind baut hohe Türme und zählt bis 10. Wahrscheinlich wird es bald rechnen können.
</entwurf>
```

## 4. Test vom 25.12.2026

Die Prompts 2 bis 5 liefen in Ollama 0.40.26, jeweils mit Prompt 1 als System-Prompt, mit Temperature 0,7 und 0,2 und je drei Wiederholungen. Jede Antwort wurde mit den Stichpunkten verglichen. Als fehlerfrei zählt sie nur, wenn nichts erfunden, verändert oder weggelassen ist.

| Modell | Fehlerfrei | Mit Erfundenem | Leer |
|---|---|---|---|
| qwen3:30b, mit Denkmodus | 21 von 24 | 0 | 0 |
| qwen3.5:9b, ohne Denkmodus | 7 von 24 | 15 | 0 |
| qwen3.5:9b, mit Denkmodus | 10 von 24 | 5 | 8 |
| qwen4:35b, ohne Denkmodus | 11 von 24 | 12 | 0 |
| qwen4:35b, mit Denkmodus | 12 von 24 | 11 | 0 |

`qwen4:35b` steht hier für `qwen4:35b-a3b` in der Quantisierung Q4_K_M (37 GB).

| Fehlerfreie Antworten | qwen3:30b, mit Denkmodus | qwen3.5:9b, ohne Denkmodus | qwen3.5:9b, mit Denkmodus | qwen4:35b, ohne Denkmodus | qwen4:35b, mit Denkmodus |
|---|---|---|---|---|---|
| 2 Bericht aus Stichpunkten | 5 von 6 | 0 von 6 | 4 von 6 | 0 von 6 | 0 von 6 |
| 3 Stil mit Beispielen | 6 von 6 | 4 von 6 | 0 von 6 | 6 von 6 | 6 von 6 |
| 4 Erst ordnen, dann schreiben | 6 von 6 | 0 von 6 | 1 von 6 | 0 von 6 | 1 von 6 |
| 5 Entwurf prüfen | 4 von 6 | 3 von 6 | 5 von 6 | 5 von 6 | 5 von 6 |

- Das kleine Modell `qwen3.5:9b` erfindet ohne Denkmodus häufig etwas dazu, zum Beispiel Marte-Meo-Elemente, die niemand notiert hat.
- Mit Denkmodus klappt Prompt 2 besser. Bei anderen Prompts bleiben Antworten leer, weil die Überlegungen den Kontext von 8192 Tokens aufbrauchen.
- `qwen4:35b` lässt keine Antwort leer und ist bei Prompt 3 in allen Läufen fehlerfrei. Bei Prompt 2 und 4 dichtet es aber fast immer etwas dazu, mit Denkmodus oft nur Kleinigkeiten.
- Eine Temperature von 0,2 brachte keinen klaren Vorteil: 33 von 60 fehlerfreien Antworten, mit 0,7 waren es 28.

**Grenzen:** Pro Prompt gab es nur einen Satz Stichpunkte. Test und Bewertung liefen mit Claude Code, eine zweite unabhängige Bewertung fehlt. Im Test stand in der Rolle des System-Prompts zusätzlich der Name des Trägers.

## 5. Checkliste für die Fachkraft

- [ ] **Faktentreue:** Gibt es zu jeder Aussage einen Stichpunkt?
- [ ] **Vollständigkeit:** Kommt jeder Stichpunkt im Text vor?
- [ ] **Ton:** Ist der Text wertschätzend, ohne Schwieriges wegzulassen?
- [ ] **Verständlichkeit:** Verstehen Eltern den Text ohne Fachwissen?

## 6. Versionen

| Version | Datum | Änderung |
|---|---|---|
| 1.0 und 1.1 | 01.05.2026 | Erste Fassungen, siehe [Stand vom 01.05.2026](https://github.com/IISNAPII/AI_Entwicklungsberichte/tree/f3a7fb1) |
| 2.0 | 25.12.2026 | Für ein lokales Modell gekürzt. Keine abgeleiteten Maßnahmen mehr, „Keine Angabe“ bei Lücken |
| 2.1 | 25.12.2026 | Haltung aus dem Bildungsplan des Trägers und Marte-Meo-Elemente mit Umschreibungen für Eltern ergänzt |

## 7. Quellen

- Namen der Marte-Meo-Elemente (S. 50): Burri, R. (2020). *Förderung des Selbstvertrauens mit Marte Meo: Die Marte-Meo-Methode als Möglichkeit zur schulischen Förderung von Kindern traumatisierter Eltern.* Schweizerische Zeitschrift für Heilpädagogik, 26(2), 48–52. https://ojs.szh.ch/zeitschrift/article/view/853
- Fragen Wann, Was und Wozu nach Maria Aarts (S. 17): Hampel, I. (2014). *Die Kommunikationsmethode Marte Meo als neuronale Entwicklungsstimulation für Vorschulkinder mit speziellen Bedürfnissen in der vertiefenden Diskussion mit ExpertInnen* [Masterarbeit, Technische Universität Dresden]. https://nbn-resolving.org/urn:nbn:de:bsz:14-qucosa-141363
- Die Umschreibungen für Eltern sind frei formuliert und noch nicht fachlich geprüft.

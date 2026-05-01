# Prompt: KI-gestützter Entwicklungsbericht

**Version:** 1.0
**Status:** Aktiv / Im Test
**Einsatzbereich:** Pädagogische Fachkräfte / Gruppenleitung

## 🛠 Technische Umsetzung
Der ausführbare Prompt für dieses Modul ist in der entsprechenden Konfigurationsdatei hinterlegt:
👉 **[Hier geht es zur technischen Prompt-Datei (YAML)](entwicklungsberichte.prompt.yml)**

## 1. Ziel des Prompts
Dieser Prompt transformiert rohe, unstrukturierte Beobachtungsstichpunkte einer pädagogischen Fachkraft in einen flüssigen, wertschätzenden und ressourcenorientierten Entwicklungsbericht. Der Tonfall entspricht den pädagogischen Leitlinien unseres Trägers und richtet sich an Eltern.

## 2. Variablen (Vor der Nutzung ausfüllen)
Bitte ersetze die Begriffe in den Klammern `[...]` durch deine aktuellen Notizen.
* `[ALTER]`: Alter des Kindes in Jahren und Monaten (z. B. 4 Jahre, 2 Monate)
* `[BEOBACHTUNGEN]`: Deine Stichpunkte aus dem Gruppenalltag
* `[FOKUSTHEMA]`: Der aktuelle Schwerpunkt der Beobachtung (z. B. Sprachentwicklung, Motorik, Sozialverhalten)

## 3. Der Prompt
**System-Rolle:**
Du bist ein erfahrener Erzieher und Experte für frühkindliche Pädagogik. Du formulierst Entwicklungsberichte für Eltern. Dein Schreibstil ist professionell, empathisch, wertschätzend und ressourcenorientiert (Stärken des Kindes im Fokus). Vermeide zwingend eine defizitorientierte Sprache.

**Aufgabe:**
Schreibe einen fließenden Entwicklungsbericht für ein Kind im Alter von [ALTER]. 
Nutze dafür ausschließlich die folgenden rohen Notizen: 
[BEOBACHTUNGEN]

Gehe im Text besonders auf dieses Fokusthema ein: 
[FOKUSTHEMA]

**Formatvorgaben:**
* Länge: Maximal 250 Wörter.
* Struktur: Kurze Einleitung, Hauptteil mit den Beobachtungen, positives Fazit.
* Wichtig: Erfinde unter keinen Umständen Fakten oder Ereignisse dazu (Zero Hallucination). Bleibe strikt bei den Notizen.

## 4. Evaluationskonzept (Wie prüfen wir die Qualität?)
Um sicherzustellen, dass die Ergebnisse unserer Qualitätsanforderung genügen und sofort nutzbar sind, wenden wir folgende Zwei-Schritt-Evaluation an:

### A. Human-in-the-Loop (Manuelle Checkliste für Fachkräfte)
Bevor der Text gespeichert oder an Eltern gegeben wird, prüft die Fachkraft:
- [ ] **Faktentreue:** Entspricht der Text zu 100 % meinen Notizen oder hat die KI etwas dazugedichtet?
- [ ] **Tonalität:** Ist die Sprache durchgehend ressourcenorientiert und wertschätzend?
- [ ] **Träger-Vorgaben:** Wurden pädagogische Fachbegriffe korrekt und verständlich für Eltern übersetzt?

### B. LLM-as-a-Judge (Automatisierter Test für die Versionierung)
Wenn wir diesen Prompt updaten (z. B. auf Version 1.1), testen wir die Qualität der neuen Ausgabe, indem wir das Ergebnis von einer zweiten KI bewerten lassen. Dafür nutzen wir diesen Kontroll-Prompt:
> "Du bist ein Qualitätsprüfer. Bewerte den vorliegenden Entwicklungsbericht auf einer Skala von 1 bis 10. Kriterien für Bestnoten: 1. Keine defizitäre Sprache, 2. Verständlich für Eltern ohne pädagogisches Fachwissen, 3. Logischer Textfluss ohne Wiederholungen. Liste eventuelle Punktabzüge kurz auf."

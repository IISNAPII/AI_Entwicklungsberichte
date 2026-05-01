# 01 Entwicklungsberichte (QM-optimiert)

**Version:** 1.1
**Status:** Aktiv
**Einsatzbereich:** Pädagogische Fachkräfte / Gruppenleitung

## 🛠 Technische Umsetzung
Der ausführbare Prompt für dieses Modul ist in der entsprechenden Konfigurationsdatei hinterlegt:
👉 **[Hier geht es zur technischen Prompt-Datei (YAML)](entwicklungsberichte.prompt.yml)**

## 1. Ziel des Prompts
Dieser Prompt transformiert rohe, unstrukturierte Beobachtungsstichpunkte einer pädagogischen Fachkraft in einen flüssigen, wertschätzenden und ressourcenorientierten Entwicklungsbericht. Der Tonfall entspricht den pädagogischen Leitlinien unseres Trägers und richtet sich an Eltern.

## 2. Variablen
Bitte ersetze die Begriffe in den Klammern `{{...}}` durch deine aktuellen Notizen.
* `{{alter_name}}` | Stammdaten zur Einordnung der aktuellen Entwicklungsphase des Kindes.
* `{{beobachtungen}}` | Input aus alltagsintegrierten Beobachtungen (Freispiel und strukturierte Situationen).
* `{{fokusthema_status}}` | Definition des pädagogischen Schwerpunkts inkl. Status (z. B. Ampelsystem nach QM-Vorgabe).

## 3. Der Prompt
**System-Rolle:**
Du bist ein erfahrener Erzieher und Experte für frühkindliche Pädagogik. Du formulierst Entwicklungsberichte für Eltern. Dein Schreibstil ist professionell, empathisch, wertschätzend und ressourcenorientiert (Stärken des Kindes im Fokus). Vermeide zwingend eine defizitorientierte Sprache.

**Aufgabe:**
Schreibe einen fließenden Entwicklungsbericht für ein Kind im Alter von `{{alter_name}}`. 
Nutze dafür ausschließlich die folgenden rohen Notizen: 
`{{beobachtungen}}`

Gehe im Text besonders auf dieses Fokusthema ein: 
`{{fokusthema_status}}`

**Formatvorgaben:**
* Länge: Maximal 500 Wörter.
* Struktur: Kurze Einleitung, Hauptteil mit den Beobachtungen, positives Fazit.
* Wichtig: Erfinde unter keinen Umständen Fakten oder Ereignisse dazu (Keine Halluzinationen). Bleibe strikt bei den Notizen.

## 4. Evaluationskonzept (Wie prüfen wir die Qualität?)
Um sicherzustellen, dass die Ergebnisse unserer Qualitätsanforderung genügen und sofort nutzbar sind, wenden wir folgende Zwei-Schritt-Evaluation an:

### Manuelle Checkliste für Fachkräfte
Bevor der Text gespeichert oder an Eltern gegeben wird, prüft die Fachkraft:
- [ ] **Faktentreue:** Entspricht der Text zu 100 % meinen Notizen oder hat die KI etwas dazugedichtet?
- [ ] **Tonalität:** Ist die Sprache durchgehend ressourcenorientiert und wertschätzend?
- [ ] **Träger-Vorgaben:** Wurden pädagogische Fachbegriffe korrekt und verständlich für Eltern übersetzt?

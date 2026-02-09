# TTX Business Type Helper

Ein KI-gestütztes Google Apps Script zur automatischen Klassifizierung von Unternehmen nach Geschäftstypen.

## Was macht das Programm?

Dieses Skript analysiert Firmennamen aus einer Google Sheets-Liste und ordnet sie automatisch vordefinierten Geschäftstypen zu. Es nutzt die OpenAI Responses API (GPT-5.2) mit optimiertem Prompt Caching für schnelle und kosteneffiziente Verarbeitung großer Unternehmenslisten.

## Hauptfunktionen

### 1. Automatische Klassifizierung
- Liest Firmennamen aus Spalte A des "companies"-Sheets
- Klassifiziert jeden Firmennamen in eine von 458+ vordefinierten Geschäftskategorien
- Schlägt optional speziellere/spezifischere Kategorien vor

### 2. Batch-Verarbeitung
- Verarbeitet bis zu 100 Firmennamen pro API-Aufruf
- Automatische Fortsetzung über zeitgesteuerte Trigger (alle 60 Sekunden)
- Fortschritt wird gespeichert und kann jederzeit fortgesetzt werden

### 3. Optimiertes Prompt Caching
- **Extended Caching (24h)**: Cache bleibt bis zu 24 Stunden aktiv
- **Cache-Key**: Verbessert Cache-Hit-Raten für identische Prompts
- **Kostenersparnis**: Bis zu 90% Reduktion der Input-Token-Kosten ab dem 2. Batch
- **Performance**: Bis zu 80% schnellere API-Antworten durch Caching

### 4. Fortschritts-Tracking
- Visueller Status im Sheet: "KI-Prüfung läuft" während der Verarbeitung
- Detailliertes Logging in den Ausführungsprotokollen
- Cache-Performance-Metriken in den Logs

## Wie funktioniert es?

### Datenstruktur

**Input (Spalte A - "company"):**
- Firmennamen (eine pro Zeile)

**Output:**
- **Spalte B ("business_type_match")**: Hauptkategorie aus der vordefinierten Liste
- **Spalte C ("business_type_new")**: Optional - speziellere Kategorie

### Verarbeitungsprozess

1. **Batch-Start (100 Zeilen)**
   - Alle 100 Zeilen zeigen "KI-Prüfung läuft" in Spalte B
   - Firmennamen werden an OpenAI API gesendet

2. **KI-Analyse**
   - OpenAI GPT-5.2 analysiert jeden Firmennamen
   - Wählt passenden Geschäftstyp aus der vordefinierten Liste
   - Schlägt optional speziellere Kategorie vor

3. **Ergebnisse schreiben**
   - Spalte B: Gefundener Geschäftstyp (oder leer wenn nicht eindeutig)
   - Spalte C: Speziellere Kategorie (nur wenn zutreffend)
   - "KI-Prüfung läuft" wird überschrieben

4. **Nächster Batch**
   - Automatische Fortsetzung nach 60 Sekunden
   - Wiederholt sich bis alle Zeilen verarbeitet sind

### Prompt Caching - Technische Details

**Was wird gecacht?**
- Developer Message (~1.500 Tokens)
- User Prompt Template (~200 Tokens)
- Liste aller 458+ erlaubten Geschäftstypen (~800-1.000 Tokens)
- **Gesamt: ~2.500-2.700 Tokens werden gecacht**

**Nur die variablen Firmennamen (~500-1.000 Tokens) werden bei jedem Batch neu verarbeitet!**

**Cache-Retention:**
- **24 Stunden**: Cache bleibt aktiv, auch bei Pausen zwischen Batches
- **Cache-Key**: `ttx-business-type-v1` - bei Änderungen am Prompt Version hochzählen

**Erwartete Cache-Performance:**
- **Batch 1**: 0% Cache-Hit (Cache wird aufgebaut)
- **Batch 2+**: 97-98% Cache-Hit (optimal!)

## Setup & Konfiguration

### 1. Installation
1. Öffne Google Sheets mit deiner Firmenliste
2. Stelle sicher, dass es ein Sheet namens "companies" gibt
3. Firmennamen müssen in Spalte A stehen (ab Zeile 2, Header in Zeile 1)
4. Öffne Apps Script Editor: **Erweiterungen → Apps Script**
5. Kopiere den Code aus `business_type_helper` ins Script

### 2. API-Key einrichten
1. Im Google Sheet: **Menü → Business Type Classifier → Set OpenAI API Key**
2. OpenAI API Key eingeben
3. Der Key wird sicher in Script Properties gespeichert

### 3. Verarbeitung starten
1. **Menü → Business Type Classifier → Start / Resume classification**
2. Das Skript verarbeitet automatisch alle Firmennamen
3. Fortschritt wird gespeichert - kann jederzeit unterbrochen werden

### 4. Verarbeitung stoppen
1. **Menü → Business Type Classifier → Stop (disable trigger)**
2. Trigger wird entfernt, Verarbeitung stoppt

### 5. Von vorne beginnen
1. **Menü → Business Type Classifier → Reset progress (start from top)**
2. Setzt Fortschritt zurück auf Zeile 2

## Monitoring & Logs

### Logs anschauen
1. Apps Script Editor öffnen
2. Links: **Ausführungen** klicken
3. Auf eine Ausführung klicken → Logs erscheinen

### Wichtige Log-Informationen

```
=== Starting batch processing ===
Processing from row 102
Reading range: companies!A102:A201
Found 100 non-empty companies out of 100 rows
Writing status "KI-Prüfung läuft" to ALL 100 cells in batch
Status written to sheet
Calling OpenAI API for 100 companies...
Sending request to OpenAI (100 companies)...
OpenAI API responded with status 200
Prompt Caching: 2680/2750 tokens cached (97.5% hit rate)  ← Cache funktioniert!
Received 100 results from API
Writing results to sheet (rows 102-201)...
Results written successfully
=== Batch complete. Next row: 202 ===
```

### Cache-Performance überwachen

Ab dem 2. Batch sollte im Log stehen:
```
Prompt Caching: 2680/2750 tokens cached (97-98% hit rate)
```

**Interpretation:**
- **0% Cache-Hit**: Normal beim ersten Batch (Cache wird aufgebaut)
- **97-98% Cache-Hit**: Optimal! Prompt Caching funktioniert perfekt
- **< 50% Cache-Hit**: Problem - Cache wurde evicted oder Cache-Key geändert

## Geschäftstyp-Kategorien

Das Skript klassifiziert in **458+ vordefinierte Kategorien**, darunter:

### Hauptbereiche
- **Land-, Forst-, Fischereiwirtschaft**: Ackerbaubetrieb, Viehzuchtbetrieb, Weinbaubetrieb, etc.
- **Bergbau & Rohstoffe**: Kohlebergbau, Erzbergbau, Steinbruch, etc.
- **Fertigung & Produktion**: Maschinenbauer, Fahrzeughersteller, Möbelhersteller, etc.
- **Einzelhandel**: Supermarkt, Bäckerei, Elektronikmarkt, Baumarkt, etc.
- **Großhandel**: Baustoffhandel, Lebensmittelgroßhandel, etc.
- **Gastronomie**: Restaurant, Café, Bar, Caterer, etc.
- **Beherbergung**: Hotel, Pension, Ferienwohnung, etc.
- **Gesundheitswesen**: Allgemeinmediziner, Facharzt, Zahnarzt, Klinik, etc.
- **Transport & Logistik**: Spedition, Taxiunternehmen, Lagerbetreiber, etc.
- **Bauwesen**: Hochbauunternehmen, Dachdeckerbetrieb, SHK-Betrieb, etc.
- **Immobilien**: Immobilienmakler, Hausverwaltung, Facility-Management, etc.
- **Finanzdienstleistungen**: Bank, Versicherung, Vermögensverwaltung, etc.
- **Beratung**: Steuerberatung, Rechtsanwaltskanzlei, IT-Beratung, etc.
- **IT & Telekommunikation**: Softwareentwicklung, IT-Systemhaus, Cloud-Anbieter, etc.
- **Medien & Werbung**: Werbeagentur, Verlag, PR-Agentur, etc.
- **Öffentliche Einrichtungen**: Verwaltung, Schulen, Hochschulen, etc.
- **Persönliche Dienstleistungen**: Friseursalon, Kosmetikstudio, Textilreinigung, etc.

**Vollständige Liste**: Siehe Variable `ALLOWED_BUSINESS_TYPES` im Code

## KI-Klassifizierungs-Regeln

### Hauptregeln
1. **Nur Firmenname verwenden**: Keine Websuche, keine externen Annahmen
2. **Exakte Übereinstimmung**: business_type_match MUSS aus der vordefinierten Liste stammen
3. **Bei Unsicherheit**: null zurückgeben (besser keine Klassifizierung als falsche)
4. **Ortsnamen/Rechtsformen allein**: Kein ausreichendes Signal für Klassifizierung

### business_type_new (optional)
- Nur setzen wenn business_type_match gesetzt ist
- MUSS ein einzelnes Substantiv im Singular sein
- MUSS echte Spezialisierung sein (nicht nur Synonym)
- Beispiele:
  - ✅ business_type_match = Facharzt, business_type_new = Orthopäde
  - ✗ business_type_match = Bäckerei, business_type_new = Bäcker (nur Synonym)

## Technische Details

### Konfiguration (im Code)
```javascript
const MODEL = "gpt-5.2";              // OpenAI Modell
const BATCH_SIZE = 100;                // Firmennamen pro Batch
const COL_COMPANY = 1;                 // Spalte A (Input)
const COL_MATCH = 2;                   // Spalte B (Output)
const COL_NEW = 3;                     // Spalte C (Output)
```

### API-Aufruf
- **Endpoint**: `https://api.openai.com/v1/responses`
- **Model**: gpt-5.2
- **Prompt Cache Retention**: 24h
- **Prompt Cache Key**: ttx-business-type-v1
- **Response Format**: JSON Schema (Structured Outputs)

### Script Properties (automatisch gespeichert)
- `OPENAI_API_KEY`: Dein OpenAI API-Key
- `TT_NEXT_ROW`: Nächste zu verarbeitende Zeile
- `TT_TRIGGER_ID`: ID des aktiven zeitgesteuerten Triggers

## Kosten & Performance

### Typische Kosten (geschätzt)
**Ohne Caching:**
- ~2.750 Tokens Input pro Batch
- Bei 1.000 Firmen = 10 Batches = 27.500 Input Tokens

**Mit Caching (ab Batch 2):**
- ~70 Tokens Input pro Batch (97% gecacht)
- Bei 1.000 Firmen = 2.750 + (9 × 70) = 3.380 Input Tokens
- **Ersparnis: ~87% der Input-Token-Kosten!**

### Performance
- **Ohne Cache**: ~7-10 Sekunden pro Batch
- **Mit Cache**: ~5-7 Sekunden pro Batch (bis zu 80% schneller)

## Troubleshooting

### Problem: Keine Ergebnisse werden geschrieben
**Lösung**: Prüfe die Logs (Apps Script Editor → Ausführungen). Häufige Ursachen:
- Falsches Sheet (muss "companies" heißen)
- Leere Zeilen in Spalte A
- API-Fehler (in Logs sichtbar)

### Problem: "Cannot call SpreadsheetApp.getUi() from this context"
**Lösung**: Dieser Fehler wurde gefixt. Das Skript verwendet jetzt nur noch Logging statt UI-Alerts.

### Problem: Cache-Hit-Rate unter 50%
**Mögliche Ursachen:**
- Cache wurde evicted (inaktiv > 24h)
- Prompt wurde geändert (dann Cache-Key auf v2 ändern)
- Zu hohe Request-Rate (> 15 Requests/Minute)

### Problem: "Sheet 'companies' not found"
**Lösung**:
1. Stelle sicher, dass dein Sheet exakt "companies" heißt (lowercase!)
2. Oder ändere den Sheet-Namen im Code (beide Stellen wo `getSheetByName("companies")` steht)

## Version History

### Aktuelle Version (Februar 2026)
- ✅ Extended Prompt Caching (24h)
- ✅ Cache-Key für optimale Cache-Hit-Raten
- ✅ Explizite Sheet-Referenzierung ("companies")
- ✅ Umfangreiches Debug-Logging
- ✅ Fix für getUi()-Probleme in Trigger-Kontext
- ✅ Visueller Status während Verarbeitung

## Support & Weiterentwicklung

### Cache-Key Version ändern
Wenn du den Prompt anpasst (z.B. Business Types Liste aktualisierst):
```javascript
prompt_cache_key: "ttx-business-type-v2"  // Version hochzählen
```

### Batch-Größe anpassen
```javascript
const BATCH_SIZE = 50;  // Kleinere Batches für Tests
```

### Anderes Sheet verwenden
Ändere beide Vorkommen von:
```javascript
.getSheetByName("companies")
```
auf deinen Sheet-Namen.

---

**Entwickelt für TTX zur effizienten Klassifizierung großer Unternehmenslisten.**

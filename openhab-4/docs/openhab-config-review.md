# OpenHAB-Konfiguration: Prüf- und Verbesserungsplan

Diese Datei enthält den aus der Konfiguration abgeleiteten Arbeitsplan. Die Befunde vor der Umsetzung gegen die jeweiligen Dateien prüfen.

## Aufgaben

| ID | Priorität | Aufgabe | Aufwand | Abhängig von |
| --- | --- | --- | ---: | --- |
| A | Hoch | API-Zugangsdaten aus versionierten Dateien entfernen | 1 h | — |
| B | Hoch | HTTP-Endpunkte auf HTTPS umstellen | 15 min | — |
| C | Hoch | Doppelte SunProtection-Rules bereinigen | 30 min | — |
| D | Hoch | Fehlende Item-Definitionen prüfen und ergänzen | 2 h | — |
| E | Mittel | Item-Namen vereinheitlichen | 3 h | D |
| F | Mittel | `Forscast` in `Forecast` korrigieren, einschließlich Referenzen | 1 h | E |
| G | Mittel | Fehlende Gruppen Definitionen prüfen und ergänzen | 1 h | — |
| H | Niedrig | `Heating.rules` refaktorisieren | 4 h | — |
| I | Niedrig | HTTP Error-Handling ergänzen | 2 h | A, B |
| J | Niedrig | Veraltete auskommentierte Codes entfernen | 1 h | — |
| K | Niedrig | Log-Level vereinheitlichen | 2 h | — |
| L | Niedrig | Dokumentation am finalen Stand ergänzen | 3 h | A–K |

## Aufgaben-Graph

Pfeile zeigen Abhängigkeiten. Aufgaben ohne Eingangspfeil können parallel bearbeitet werden; `L` ist der abschließende Dokumentationsschritt.

```mermaid
flowchart LR
    subgraph HOCH["Hoch: kritische Fehler"]
        direction TB
        A["A: API-Keys auslagern<br/>1 h"]
        B["B: HTTP auf HTTPS umstellen<br/>15 min"]
        C["C: Doppelte Rules entfernen<br/>30 min"]
        D["D: Fehlende Items definieren<br/>2 h"]
    end

    subgraph MITTEL["Mittel: Inkonsistenzen"]
        direction TB
        E["E: Item-Namen vereinheitlichen<br/>3 h"]
        F["F: Forscast nach Forecast korrigieren<br/>1 h"]
        G["G: Gruppen Definitionen vervollständigen<br/>1 h"]
    end

    subgraph NIEDRIG["Niedrig: Verbesserungen"]
        direction TB
        H["H: Heating.rules refaktorisieren<br/>4 h"]
        I["I: HTTP Error-Handling ergänzen<br/>2 h"]
        J["J: Veraltete Codes entfernen<br/>1 h"]
        K["K: Log-Level vereinheitlichen<br/>2 h"]
        L["L: Dokumentation am finalen Stand ergänzen<br/>3 h"]
    end

    A --> I
    B --> I
    D --> E
    E --> F

    C --> L
    F --> L
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L

    classDef high fill:#fde2e2,stroke:#b91c1c,color:#000;
    classDef medium fill:#fff4d6,stroke:#b45309,color:#000;
    classDef low fill:#e2f0e2,stroke:#2f7d32,color:#000;

    class A,B,C,D high;
    class E,F,G medium;
    class H,I,J,K,L low;
```

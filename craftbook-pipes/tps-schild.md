---
label: TPS-Schild
layout: default
order: 495
icon: pulse
---

# Redstone-TPS-Schild

Verfügbar ab **PipesRemastered 1.1.0**.

Mit einem TPS-Schild kannst du deine Anlage nur dann freigeben, wenn der Server ausreichend flüssig läuft. Der Hebel ist **AN, sobald der Mittelwert der letzten 30 Sekunden mindestens 15 TPS beträgt**. Unterhalb dieser Schwelle ist er AUS. Bei genau 15 TPS bleibt die Freigabe AN.

## Aufbau

1. Platziere einen vollen Block.
2. Befestige vorne ein normales Wandschild und schreibe **`[TPS]` in die zweite Zeile**.
3. Befestige auf der gegenüberliegenden Seite desselben Blocks einen Hebel. Dieser Hebel ist der Redstone-Ausgang.
4. Verbinde den Hebel mit dem Freigabeeingang deiner Anlage, beispielsweise über eine UND-Schaltung mit deinem normalen Ein-/Ausschalter.

Von der Seite gesehen: **Wandschild — Vollblock — Hebel**.

Die Beschriftung wird automatisch ergänzt:

| Zeile | Anzeige |
| --- | --- |
| 1 | TPS-Freigabe |
| 2 | `[TPS]` |
| 3 | Aktueller 30-Sekunden-Mittelwert, z. B. `19,97 TPS (30s)` |
| 4 | Globale Freigabeschwelle, standardmäßig `ab 15 TPS` |

Lass Zeile 3 und 4 beim Erstellen leer. Nachträglich eingetragene Zahlen werden durch die Anzeige ersetzt; sie ändern den Schwellwert nicht. Ein stehendes oder hängendes Schild wird für diese Schaltung nicht unterstützt.

## Verhalten

- Alle TPS-Schilder auf demselben Server verwenden dieselbe Messung und denselben Schwellwert. Es gibt keine individuellen TPS-Einstellungen pro Schild.
- Der Ausgang ist binär: **Signalstärke 15 bei AN**, sonst **0**. Die Signalstärke entspricht nicht dem gemessenen TPS-Wert.
- Gemessen wird über **30 reale Sekunden**, nicht über die letzten 600 Ticks. Damit wird ein TPS-Einbruch im richtigen Zeitfenster berücksichtigt.
- Nach einem Server- oder Plugin-Neustart bleibt die Freigabe während der ersten 30 Sekunden AUS. Das Schild zeigt währenddessen `Messung läuft...`.
- Anzeige und Ausgang werden ungefähr einmal pro Sekunde abgeglichen. Bei sehr vielen Schildern wird die Verarbeitung auf mehrere Ticks verteilt.
- Während der Server vollständig hängt, kann auch kein Redstone-Zustand geändert werden. Nach Fortsetzung fließt die Pause in die Messung ein.
- Die Schaltung arbeitet nur in geladenen Chunks. Sie lädt keine Chunks nach.
- Das Entfernen oder Umbenennen eines geladenen TPS-Schilds schaltet dessen vorhandenen Ausgang ab.

Ein TPS-Schild schaltet deine Anlage nicht von selbst um: Die angeschlossene Redstone-Schaltung muss das Freigabesignal tatsächlich beachten.

## Für das Serverteam

In `plugins/PipesRemastered/tps-redstone.yml` steht die gemeinsame Schwelle:

```yaml
SchwellwertTPS: 15.0
```

Die Messdauer beträgt fest 30 Sekunden. Auch Schildtitel und Anzeigetexte lassen sich in dieser Datei anpassen. Fehlende Einträge werden ergänzt. Mit `/pipe reload` wird die Konfiguration neu geladen; das bereits laufende Messfenster bleibt dabei erhalten.

Die Berechtigung `pipesremastered.tps.create` erlaubt das Erstellen von TPS-Schildern und ist standardmäßig für Spieler aktiv. Übliche Bau- und Schutzrechte gelten weiterhin.

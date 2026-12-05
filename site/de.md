---
tagline: Zeigt die Reichweite der gerade benutzten Flächenaktion als Markierung im Spiel.
summary: ActionEffectRange ist ein kostenloses, inoffizielles Dalamud-Plugin für Final Fantasy XIV. Es zeichnet die Fläche, die deine AoE-Aktion gerade getroffen hat, als Ergänzung zu den Effekten des Spiels.
---

## features

- **Reichweiten-Overlay:** Nach einer AoE-Aktion wird ihre Fläche dort gezeichnet, wo sie gelandet ist, als Kreis, Kegel, Linie, Ring oder Kreuz.
- **Farben für Hilfe und Schaden:** Heil- und Unterstützungsaktionen und Schadensaktionen bekommen eigene Farben und lassen sich einzeln abschalten.
- **Begleiter und Bodenziele:** Auch Aktionen deines Begleiters, deiner beschworenen Gefährten und Aktionen mit Bodenziel können gezeichnet werden.
- **Vorschau beim Wirken:** Während du eine AoE-Aktion wirkst, kann ihre Reichweite bis zum Ende des Zaubers angezeigt werden, in PvE-Gebieten.
- **Einstellbarer Stil:** Randstärke, Deckkraft der Füllung, Glätte, Verzögerung und Anzeigedauer sind einstellbar, große AoEs lassen sich nur als Ring oder gar nicht zeichnen.
- **Korrekturen pro Aktion:** Eine Blacklist sowie eigene AoE-Typen und Kegelwinkel korrigieren die Darstellung einzelner Aktionen.

## details

ActionEffectRange ist ein kostenloses, inoffizielles Drittanbieter-Plugin für das Plugin-Framework Dalamud und steht in keiner Verbindung zu Square Enix. Es ist ein Fork des Plugins von yomishino und wird gepflegt, damit es mit aktuellen Dalamud-Versionen läuft.

Die Formen werden auf einem Overlay ohne Wissen über das Gelände gezeichnet. Je nach Boden und Kamerawinkel können sie verzerrt wirken oder scheinbar in der Luft schweben. Kleine Abweichungen durch die Netzwerklatenz lassen sich nicht vermeiden.

Manche Daten, etwa Kegelwinkel, stehen nicht im Spielclient und müssen von Hand ermittelt werden. Nach einem Spielupdate können neue oder geänderte Aktionen falsch gezeichnet werden, bis die Daten nachgezogen sind; über die erweiterten Optionen kannst du einzelne Aktionen selbst korrigieren.

## install

1. Füge dieses Repository zu den experimentellen Plugin-Quellen von Dalamud hinzu:

```
https://raw.githubusercontent.com/RenNagasaki/MyDalamudPlugins/master/pluginmaster.json
```

2. Suche im Dalamud-Plugin-Installer nach ActionEffectRange und installiere es.
3. Die Einstellungen öffnest du jederzeit mit `/actioneffectrange`.

## requirements

- Final Fantasy XIV mit XIVLauncher und Dalamud

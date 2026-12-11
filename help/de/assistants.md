---
title: Quoriverse in ChatGPT oder Claude nutzen
summary: Quoriverse als Connector verbinden und Abläufe per Chat starten.
order: 12
group: faq
---
Du kannst Quoriverse aus ChatGPT oder Claude nutzen, ohne einen API-Schlüssel zu kopieren. Du meldest dich einmal mit deinem Quoriverse-Konto an und erlaubst den Zugriff.

**ChatGPT:** Einmalig am Computer auf chatgpt.com einrichten, danach auch in der App nutzbar.

1. Öffne auf chatgpt.com Einstellungen › Connectors (sind eigene Connectors ausgeblendet, aktiviere unter «Erweitert» den Entwicklermodus) und wähle **Erstellen**.
2. Name: Quoriverse. Füge die Server-Adresse `https://app.quoriverse.com/mcp` ein. Authentifizierung: OAuth.
3. Melde dich bei Quoriverse an, prüfe die Berechtigungen und tippe auf **Allow**. Mit **Ablehnen** wird nichts verbunden.
4. Füge im Chat Quoriverse über das +-Menü hinzu und schreibe: «Erstelle einen Creator-Post zu Cold Brew.»

**Claude** (Computer und Handy-App): Öffne Einstellungen › Connectors, wähle **Eigenen Connector hinzufügen**, nenne ihn Quoriverse, füge die Adresse ein und lass die OAuth-Felder leer. Tippe auf **Verbinden**, melde dich an, tippe auf **Allow** und aktiviere den Connector im Chat.

Das Portal zeigt dieselben Schritte mit Kopier-Knopf unter **Konto › API & Integrationen**. Im Portal findest du bei jedem Ablauf unter **In API nutzen** den Reiter **Im KI-Assistenten nutzen** mit einem fertigen Satz samt Marken-ID. Nach Updates den Connector neu verbinden, damit neue Funktionen erscheinen.

Die Kosten werden wie im Portal von deinem Guthaben reserviert, und ohne deine Freigabe wird nichts veröffentlicht.

Der Assistent zeigt die erzeugten Bilder direkt im Chat als kleine Vorschauen (bis zu 8, in der Reihenfolge der Slides) und bietet einen Download-Link an: ein ZIP mit den Bildern in voller Grösse und den Texten, 24 Stunden gültig, dazu einen Link zum Lauf im Portal. So kannst du prüfen, freigeben und herunterladen, ohne das Portal zu öffnen. Öffne die Links in deinem eigenen Browser; der Assistent kann sie nicht selbst öffnen.

Verbundene Assistenten siehst du unter **Konto › API & Integrationen**, mit dem Zeitpunkt der letzten Nutzung. Mit **Trennen** endet der Zugriff sofort; der Assistent muss sich neu anmelden. Läufe, die so gestartet wurden, zeigen im Guthaben-Verlauf «über ChatGPT» oder «über Claude».

Mehr für Entwickler: [MCP-Server-Dokumentation](https://github.com/tognellacom/quoriverse-docs/blob/main/mcp.md).

## Knöpfe im Chat

Wenn dein Assistent das Ergebnis zeigt, siehst du eine Quoriverse-Karte mit Slides, Caption und Hashtags. Nutze **Freigeben** (die Karte zeigt den Betrag, der abgerechnet wird), **Text bearbeiten**, **Ablehnen** oder **Im Portal öffnen**. Nach der Freigabe lädt **ZIP herunterladen** die Dateien, und **Nächster Post** bittet den Assistenten um den nächsten. Zeigt deine App keine Karten, bekommst du Vorschau und Links als Text und kannst im Chat «gib frei» sagen.

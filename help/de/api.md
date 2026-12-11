---
title: Quoriverse über die API nutzen
summary: Abläufe aus Make, Zapier, n8n oder eigenen Skripten starten.
order: 11
group: faq
---
Mit der API startest du einen Ablauf aus einem anderen Werkzeug, statt im Portal zu klicken. Alles funktioniert wie im Portal: Die Kosten werden reserviert, das Ergebnis wartet auf deine Freigabe.

1. Öffne [Konto](#/account) und dort **API & Integrationen**. Erstelle einen Schlüssel und kopiere ihn sofort: Er wird nur einmal angezeigt.
2. Öffne unter **Abläufe** einen Ablauf. Jeder Ablauf zeigt seine **API-ID** mit Kopier-Knopf.
3. Klicke auf **In API nutzen**. Du bekommst ein fertiges curl-Beispiel für genau diesen Ablauf. Es enthält den Platzhalter `$QUORIVERSE_API_KEY`, nie deinen echten Schlüssel. Lege deinen Schlüssel in dieser Umgebungsvariable ab.
4. Jedes Ergebnis zeigt seine **Lauf-ID**. Kopiere sie, wenn du den Status abfragst oder den Support kontaktierst.

Die vollständige Referenz mit allen Endpunkten findest du in der [API-Doku](https://app.quoriverse.com/docs/api).

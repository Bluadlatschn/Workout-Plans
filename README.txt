MEIN TRAINING – iPhone-Web-App

Enthalten:
- index.html: App
- manifest.json, sw.js und Icons: Installation als PWA bei HTTPS-Hosting

WICHTIG:
Die App speichert Daten lokal im Browser auf diesem iPhone (localStorage). Browserdaten nicht löschen, sonst können lokale Trainingsdaten verloren gehen. Regelmäßig über Plan bearbeiten > Backup exportieren sichern. Die JSON-Datei kann in iCloud Drive oder Google Drive abgelegt und später importiert werden.

Installation:
1. Den Inhalt dieses ZIP auf einen HTTPS-Webhost laden (z. B. GitHub Pages oder einen anderen statischen Webhost).
2. Die veröffentlichte Adresse in Safari am iPhone öffnen.
3. Teilen > Zum Home-Bildschirm.
4. App über das neue Icon starten.

Ohne HTTPS funktioniert die App als normale Webseite, aber nicht vollständig als installierbare Offline-PWA.

Bedienung:
- Übersicht: A/B/C wählen, dann Zuhause oder Arbeit.
- Pro Satz Gewicht und Wiederholungen/Zeit eintragen.
- Bei Hantelübungen kannst du z. B. „2×14“ eintragen, wenn du zwei Kurzhanteln mit je 14 kg verwendest; bei einer Hantel einfach „14“.
- Checkbox „Nächstes Mal steigern“ ist nur deine persönliche Erinnerung.
- Erst „Training abschließen“ speichert die Einheit in der Historie und Wochenübersicht.
- Plan bearbeiten: Übungen, Sätze und Messwerte ändern oder Übungen hinzufügen/entfernen.
- Gleiche Synchronisations-ID verbindet Werte zwischen Zuhause und Arbeit. Unterschiedliche IDs halten Varianten getrennt.

Die erste Version startet mit 3 Sätzen pro Übung als neutralem Ausgangswert. Bitte passe Satzanzahl und Messwerte unter „Plan bearbeiten“ an deinen tatsächlichen Plan an.

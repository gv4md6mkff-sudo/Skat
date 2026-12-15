# Skat

Skat für drei – gegen den Computer oder mit Freunden am Online-Tisch. Eine einzige Datei (`index.html`), läuft im Browser und lässt sich auf dem Handy als App auf den Home-Bildschirm legen.

## Veröffentlichen (GitHub Pages)

1. Dieses Repository auf GitHub anlegen und den Inhalt auf den Branch `main` pushen.
2. Auf GitHub: **Settings → Pages → Build and deployment → Source: „GitHub Actions“**.
3. Jeder Push auf `main` veröffentlicht die App automatisch unter `https://<benutzer>.github.io/<repo>/`.

## Online-Tisch

Außerhalb von Claude verbindet sich der Online-Tisch über einen öffentlichen MQTT-Server (HiveMQ, Ersatz: EMQX). Alle öffnen dieselbe Adresse, einer eröffnet den Tisch, die anderen treten mit dem 4-stelligen Code bei. Ein eigener Server lässt sich in den Einstellungen eintragen.

## Spielstand

Spielstand, Block und Einstellungen liegen im Browser (localStorage) des jeweiligen Geräts.

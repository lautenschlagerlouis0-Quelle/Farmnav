TRACTOR NAVI V3 – Installationspaket

INHALT
- index.html: Web-App
- manifest.webmanifest: PWA-Metadaten
- sw.js: Service Worker / App-Shell-Caching
- icon-192.png und icon-512.png: App-Symbole

AUF DEM IPHONE INSTALLIEREN
1. ZIP entpacken.
2. Alle Dateien in einen HTTPS-Webhosting-Ordner hochladen (z.B. eigener Webspace oder statisches Hosting).
3. Die HTTPS-Adresse in Safari öffnen.
4. Teilen > Zum Home-Bildschirm.
5. Standortfreigabe erlauben.

ROUTING
- Ohne ORS-API-Schlüssel: Demo-Modus (normale Auto-Route, ausdrücklich NICHT als Traktorroute geeignet).
- Für Fahrzeugmaße: kostenloses Konto/Schlüssel bei https://openrouteservice.org/dev/#/signup erstellen.
- Schlüssel in der App eintragen und "Profil & Schlüssel speichern" wählen.
- ORS-Anfrage nutzt driving-hgv mit vehicle_type=agricultural (oder hgv) und den angegebenen Maßen: Länge, Breite, Höhe, Gesamtgewicht, Achslast. ORS dokumentiert diese Parameter, berücksichtigt aber nur vorhandene OSM-Daten.
- ORS-Schlüssel wird lokal im Browser gespeichert. Für öffentliche kommerzielle Nutzung sollte ein eigener Server-Proxy verwendet werden, damit der Schlüssel nicht im Client liegt.

WICHTIGE GRENZEN
- Dies ist keine zertifizierte Traktor-Navigation und keine Fahrtfreigabe.
- ORS ist ein HGV-Router, kein speziell für Traktoren validierter Router. Landwirtschaftliche Zugangsattribute können berücksichtigt werden; Feldwegpräferenz, Anhängerschwenkbereich, Kurvenradien, tatsächliche Brückentraglast, Schranken und lokale Rechtslage sind nicht vollständig modelliert.
- OpenStreetMap-Daten sind unvollständig. Fehlende maxheight/maxweight/maxwidth-Werte bedeuten unbekannt, nicht frei.
- Die zusätzliche Overpass-Prüfung ist eine grobe Datenlücken-/Konfliktanzeige im Routenkorridor, keine vollständige Prüfung aller Route-Segmente.
- GPS-Sprachnavigation ist eine einfache Näherung auf Basis der gelieferten Schrittanweisungen; sie ersetzt kein dediziertes Navigationssystem.
- Internetverbindung ist für Karten, Routing und Overpass nötig. Die App-Shell wird gecacht, nicht die gesamte Karte oder Routingdaten.

DATENQUELLEN
OpenStreetMap-Mitwirkende; openrouteservice (ORS); Overpass API. Bitte jeweilige Nutzungsbedingungen und Attribution beachten.

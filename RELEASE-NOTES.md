Preview 30 behebt den zusaetzlichen Startfehler bei Android TV 0.20.1

Die bisherige Direct-Play-Anpassung war auf App-Version 0.19.10 begrenzt.
Android TV 0.20.1 versuchte deshalb einen Direktabruf ohne
Authentifizierung, erhielt HTTP 401 und versuchte anschliessend eine andere
Wiedergabeart. Dieser Versionsvergleich entfaellt fuer den angemeldeten TV-Client.

Die Berechtigung gilt fuer genau eine Mediendatei und Wiedergabesitzung.
Gueltige Fortschrittsmeldungen verlaengern sie waehrend der Wiedergabe.
Die Tests pruefen eine simulierte Stunde mit Fortschrittsmeldungen sowie
Ablauf ohne Fortschritt, Stop, Abmeldung und fehlende Bibliotheksrechte.

Die bestehende CasaOS-App auf Image-Tag 12.4-preview30 aktualisieren.
Fuer den Direktstart muss JELLYFIN_SecureMedia__PlaybackBaseUrl auf die eigene
vollstaendige Wiedergabe-Adresse einschliesslich Port und Basispfad gesetzt sein.
Bei ausdruecklich gewuenschtem HTTP-Betrieb im Heimnetz ausserdem
JELLYFIN_SecureMedia__AllowInsecureHttpPlayback=true setzen.
Danach die normale Jellyfin-App 0.20.1 am Fire TV neu oeffnen.

Image ghcr.io/461932-hub/jellyfin-native-security:12.4-preview30

Die aktuelle Korrektur fuer geschuetzte Cover aus Preview29 ist enthalten.
Ein laengerer Test auf dem physischen Fire TV folgt nach dem Server-Update.

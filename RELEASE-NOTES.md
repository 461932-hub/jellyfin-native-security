Preview 29 behebt fehlende Cover mit Android TV 0.20.1

Nach einem Update der Fire-TV-App auf 0.20.1 lieferte der Server keine
geschuetzten Bildadressen mehr aus. Die bisherige Cover-Anpassung war durch
einen festen Versionsvergleich auf die App-Version 0.19.10 begrenzt.

Die Cover-Anpassung erkennt jetzt den angemeldeten Android-TV-Client
unabhaengig von seiner Versionsnummer. Die Bildabfragen von 0.19.10, 0.20.0
und 0.20.1 verwenden das passende Format.

Jeder Bildabruf erfordert weiterhin eine gueltige Sitzung, aktuelle
Bibliotheksrechte und die Berechtigung fuer das angeforderte Bild.
Fuer HTTP im Heimnetz muss
JELLYFIN_SecureMedia__AllowInsecureHttpImages=true gesetzt sein.

Zum Aktualisieren die bestehende Jellyfin-App in CasaOS bearbeiten,
den Image-Tag auf 12.4-preview29 setzen und speichern.
Anschliessend die Jellyfin-App auf dem Fire TV vollstaendig beenden und
erneut oeffnen.

Image ghcr.io/461932-hub/jellyfin-native-security:12.4-preview29

Die automatischen Pruefungen decken Filmlisten mit 100 Titeln fuer alle
drei App-Versionen sowie verweigerte Zugriffe bei fehlender Anmeldung,
fehlenden Bibliotheksrechten, falschem Bild und widerrufener Sitzung ab.
Der Test am physischen Fire TV mit 0.20.1 steht nach der Installation aus.

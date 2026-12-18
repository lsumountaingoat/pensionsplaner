# Pensionsplaner

Geführter Pensionsplaner als einzelne Webseite. Nach dem Login mit einem Passwort öffnet sich der passende Planer.

Die Inhalte der Planer sind in `index.html` verschlüsselt (AES-GCM, Schlüssel aus dem Passwort mit PBKDF2-SHA-256). Ohne das richtige Passwort lassen sie sich nicht lesen. Eingaben werden nur im Browser der jeweiligen Person gespeichert.

Online über GitHub Pages: https://lsumountaingoat.github.io/pensionsplaner/

Keine Anlage- oder Steuerberatung.

#  C64-ARD-Tagesschau-RSS

## Code

### Der PHP Code:
Der PHP-Code bereitet den RSS Feed so vor, dass dies auf dem C64 (PETSCII) dargestellt werden kann.
Da die Anbieter meistens keine permanenten Abfragen gestatten, wird der Feed nur alle 30 min. aktualisiert.
Deshalb werden lauter Cachedateien erzeugt.

### .htaccess:
Die Datei ist nötig, um die URL sauber zu umschreiben.
Ohne diese Datei würde die URL so ausesehen:

www.domain.tld/nm.php?v=1

Durch die htaccess Datei sieht es nun so aus:

www.domain.tld/m/1

Was das Ganze für die ASM Programmierung leichter macht, da man nur einen Buchstaben austauschen muss und am Schluss die Zahl.

### ASM Code:
Der ASM Code ist der Teil für den C64. Hier wurde die Schrift verändert, damit Umlaute und Sonderzeichen dargestellt werden können.
Verwendet habe ich C64 Studio 7.0, damit kann der Code kompiliert werden.
Dies ist aber nicht nötig, da ich im Release das Fertige .prg ablege.

Ich bin gespannt, was es nur so an Programmen für den Wic64 geben wird.
Deshalb stelle ich den Quellcode frei zur Verfügung.

Es wäre auch noch sehr schön, dieses Programm auf einem VIC-20 zu sehen. Aber leider besitze ich noch kein VIC-20 und auch kein Wic20.
Das macht das Portieren für mich schwer.
Vielleicht findet sich ja jemand : ).

## FAQ

### Tasten reagieren nicht:

- Joystick "Autofire" abschalten (War bei mir gestern der Grund).

- WLAN-Verbindung überprüfen

- Zeigt das Wic64 Display eine IP, wenn nicht bitte erst das Wic64 konfigurieren.
(WLAN-Config.prg)


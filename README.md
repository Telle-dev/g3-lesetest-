# G3 Schalter

Inoffizielles Web-Bluetooth-Werkzeug fuer den Segway Ninebot Max G3. Keine Verbindung zu Segway. Nutzung auf eigene Gefahr.

- Seite: https://telle-dev.github.io/g3-lesetest-/ (in Bluefy auf dem iPhone oder Chrome auf Android oeffnen)
- Testseite mit Register-Scanner: https://telle-dev.github.io/g3-lesetest-/test.html

Funktionen: grosser Handy-Knopf mit Vollbild, Einstellungen (getestet: Anfahren/Zero Start; Labor-Modus fuer weitere Werte mit Ruecklesen und Zuruecksetzen), Live-Infos als Rohwerte.

Bewusst nicht enthalten: Hoechstgeschwindigkeit, Tempolimits der Gaenge, Region, Passwoerter. In Deutschland gelten fuer E-Scooter 20 km/h.

Das Koppeln ersetzt die Kopplung der Segway-App; die App will den Roller danach eventuell neu koppeln.

Der Verschluesselungs-Code (NinebotCrypto) ist eine Portierung aus HeckerHeckt/Ninebot-Max-G3-Firmware-Flasher (MIT-Lizenz, siehe THIRD_PARTY_LICENSE_HeckerHeckt.txt). Register-Namen nach https://nootnooot.codeberg.page/segway-ninebot-ble/.

# SaltCircuit – Reef Factory für Home Assistant (inoffiziell)

Integration von SaltCircuit: Zeigt Geräte von Reef Factory in Home Assistant an. Die Lampe wird nur gelesen, die Dosing Pump ATO kann zusätzlich gesteuert werden (LED, Betriebsart, Wartezeit, manuell dosieren). Inoffiziell und nicht mit Reef Factory verbunden.

| Gerät | Anbindung | Werte |
|---|---|---|
| Reef Flare (Lampe) | lokal per IP-Adresse | Gehäusetemperatur, Modus, Programm, Intensität, 7 Kanäle (berechnet) |
| Dosing Pump ATO | Vermittler in Home Assistant | Werte: heute nachgefüllt (mL), Restmenge/Füllstand laut Zähler, letzte Nachfüllung, Wasserstand (unter/ok/über), Kalibrierung (Datum, Tage, fällig), Verbindung. Steuern: Pumpe ein/aus (dauerhaft oder Pause), LED, Betriebsart, Wartezeit, manuell dosieren |

## Installation (HACS / Marketplace)
1. Einstellungen → Marketplace (bzw. HACS) → Menü → **Benutzerdefiniertes Repository / Add from link**.
2. `https://github.com/SaltCircuitLab/saltcircuit-ha-reef-factory`, Typ **Integration**.
3. Installieren, Home Assistant neu starten.
4. Einstellungen → Geräte & Dienste → Integration hinzufügen → **Reef Factory**.

## Welche Geräte müssen umgeleitet werden?
| Gerät | DNS-Umleitung nötig? | Wo im Netz? |
|---|---|---|
| Dosing Pump ATO | **Ja**: `api.reeffactory.com` muss auf Home Assistant zeigen (siehe unten), sonst sieht Home Assistant sie nicht | Eigenes Netz mit Mini-Router (empfohlen) oder Heimnetz mit DNS-Einstellung nur für die ATO |
| Reef Flare (Lampe) | **Nein**: Home Assistant verbindet selbst zur Lampe und liest nur lokal | **Im selben Netz wie Home Assistant** (z. B. Heimnetz). Hinter einem Router mit NAT, wie dem Mini-Router, findet Home Assistant sie nicht (alle Werte „nicht verfügbar“) |

Merksatz: Die ATO verbindet sich von sich aus nach außen und braucht deshalb die Umleitung. Zur Lampe verbindet Home Assistant selbst, deshalb muss sie direkt erreichbar sein.

## Reef Flare
Beim Hinzufügen gibt es kein Feld für eine IP-Adresse: Die Integration durchsucht dein Heimnetz (das /24-Netz von Home Assistant) nach Geräten, die wie eine Reef Flare antworten, und zeigt die Treffer zur Auswahl an (schon eingerichtete Lampen werden ausgelassen). Findet sie nichts, kannst du die Suche wiederholen oder (nur dann) die Adresse der Lampe selbst eintragen; die Adresse wird geprüft, es muss eine Reef Flare antworten. Gerätename vorgegeben als `Aquarium_Reef_Flare`, änderbar.

**Zuordnung über die Seriennummer:** Die Lampe wird an ihrer Seriennummer erkannt. Die IP-Adresse gilt nur, solange das Gerät dort antwortet: Fällt die Verbindung aus, sucht die Integration die Lampe im Netz (höchstens alle 10 Minuten) und übernimmt die neue Adresse automatisch.

**Automatisch entdeckt:** Sobald die Integration einmal eingerichtet ist (Lampe oder ATO), sucht sie beim Start und danach stündlich nach neuen Lampen im Netz. Gefundene erscheinen in Geräte & Dienste oben unter „Entdeckt“ und müssen nur noch bestätigt werden.

## Dosing Pump ATO
Die ATO verbindet sich mit `api.reeffactory.com:444` (TLS ohne strenge Zertifikatsprüfung). Damit Home Assistant mitlesen und steuern kann, muss dieser Name im Netz der ATO auf Home Assistant zeigen. Home Assistant leitet danach alles an die echte Cloud weiter, die Smart-Reef-App funktioniert also weiter. Es gibt zwei Wege, je nachdem, ob auf dem Home-Assistant-Rechner schon ein DNS-Server läuft.

### Weg 1: Mini-DNS (eingebaut, wenn Port 53 frei ist)
Die Integration startet einen kleinen DNS-Server auf Port 53. Er beantwortet nur `api.reeffactory.com` mit der Adresse von Home Assistant und reicht alle anderen Fragen an den normalen DNS-Server weiter. Du musst nur dafür sorgen, dass die ATO diesen DNS-Server benutzt, also im Router den DNS-Server **nur für die ATO** auf die IP von Home Assistant stellen.
- **Router mit Einstellung pro Gerät:** dort für die ATO die IP von Home Assistant als DNS-Server eintragen.
- **FRITZ!Box:** Heimnetz → Netzwerk → Netzwerkeinstellungen → IPv4 → „Lokaler DNS-Server“. Achtung: Diese Einstellung gilt für das **ganze Heimnetz**. Ist Home Assistant aus, haben dann alle Geräte keinen DNS mehr. Besser ist ein eigenes Netz nur für die ATO (siehe unten).
- **Router, der DNS pro Gerät festlegen kann:** Geht auch mit einem einzigen Router, wenn er einzelnen Geräten einen eigenen DNS-Server zuweisen oder die Anfrage für einen Namen umschreiben kann, z. B. OpenWrt, OPNsense/pfSense, UniFi, MikroTik oder Pi-hole/AdGuard Home mit Regeln pro Client. Die FRITZ!Box kann das nicht, sie kennt nur einen DNS-Server für das ganze Heimnetz. Dann gilt: ATO auf Home Assistant (oder AdGuard) als DNS, alle anderen Geräte unverändert, und die Lampe bleibt wie sie ist.
- **Eigenes Netz für die ATO (beste Lösung, empfohlen):** Die Umleitung gilt nur für die ATO, das Heimnetz bleibt unberührt, und es funktioniert mit Mini-DNS genauso wie mit AdGuard Home (dann statt der IP von Home Assistant die IP von AdGuard als DNS eintragen). Ein kleiner Router (z. B. GL.iNet Mango GL-MT300N-V2 im Router-Modus, Internet per WLAN-Repeater von der FRITZ!Box) spannt ein eigenes WLAN für die ATO auf. Dort wird unter *Netzwerk → DNS* „Manuelles DNS“ auf die IP von Home Assistant gestellt (nur dieser eine Server, ohne zweiten Eintrag), der Schutz vor DNS-Rebind-Angriffen ausgeschaltet und verschlüsseltes DNS (DoT/DoH) aus. Dann betrifft die Umleitung nur die ATO. Die ATO wird in der Smart-Reef-App auf dieses WLAN umgestellt (2,4 GHz, WPA2).

### Weg 2: Schon ein DNS-Server auf Port 53 (z. B. AdGuard Home)
Belegt schon ein DNS-Server Port 53 auf dem Home-Assistant-Rechner, startet der Mini-DNS nicht. Home Assistant zeigt dann eine Reparaturmeldung mit den Schritten. Ist AdGuard Home eingerichtet, erkennt die Integration das und zeigt die Anleitung dafür:
1. In AdGuard Home: **Filter → DNS-Umschreibungen → Umschreibung hinzufügen**, Domain `api.reeffactory.com`, IP-Adresse = IP von Home Assistant.
2. Im Router den DNS-Server der ATO auf AdGuard Home stellen (nicht auf Home Assistant).
3. ATO kurz vom Strom trennen.
Die Umschreibung trägt die Integration nicht selbst ein.

### Einrichten
1. Integration hinzufügen und „Dosing Pump ATO“ wählen. Home Assistant wartet bis zu zwei Minuten, bis sich eine ATO meldet (nach dem Einschalten oder kurzem Stromtrennen), und zeigt ihre Seriennummer (beginnt mit `RFDA`) zur Bestätigung an. Meldet sich keine, kannst du erneut warten oder (nur dann) die Seriennummer selbst eintragen.
2. Der Vermittler leitet alle Daten unverändert an die echte Cloud weiter (eigene Befehle werden nur zwischen zwei Cloud-Nachrichten eingefügt), die Adresse der Cloud wird über öffentliches DNS (1.1.1.1) ermittelt.

**Steuern (ab 0.9.0):** Befehle schickt Home Assistant so an die ATO, wie es die Cloud für die App tut. Das geht nur, solange die ATO verbunden ist. Hat die Cloud noch keine Sitzungskennung geschickt (typisch nach einem Neustart von Home Assistant, solange die App die ATO nicht abgefragt hat), meldet sich Home Assistant ab 0.10.1 selbst bei der ATO an. Die letzten Werte stehen nach einem Neustart sofort wieder da. Nach jedem Befehl wird der Status neu abgefragt.
- Schalter „LED-Hintergrundbeleuchtung“.
- Auswahl „Betriebsart“: Automatik oder Bis oberer Sensor. Aus und Pause schaltet der Schalter „Pumpe“ und der Knopf „Pause starten“.
- Auswahl „Wartezeit Automatik“: Sofort, 10, 30 oder 60 Minuten (schaltet wie in der App auf Automatik).
- Auswahl „Kalibrier-Erinnerung“: 1 Woche, 2 Wochen, 1 Monat oder 3 Monate; Sensor „Kalibrierstatus“ zeigt, ob gerade ein Genauigkeitstest läuft.
- Eingabe „Dosiermenge manuell“ (0,1 bis 50 mL) und Knopf „Manuell dosieren“.
- Die Kalibrierung selbst bleibt in der App (Messen der Menge nötig); in Home Assistant gibt es Sensoren „Kalibrierdatum“, „Tage bis Kalibrierung“, „Kalibrierfaktor“ und die Warnung „Kalibrierung fällig“.
- Der Wasserstand erscheint als Text: -1 = unter, 0 = ok, 1 = über (-1 und 1 noch nicht mit den Schwimmern geprüft; der Rohwert steht im Attribut `rohwert`).

**Notbetrieb ohne Cloud:** Ist die Reef-Factory-Cloud nicht erreichbar (z. B. Internetausfall), nimmt Home Assistant die ATO selbst an, quittiert ihre Anmeldung und fragt den Status ab, wie es die Cloud tut. Der Verbindungsaufbau zur Cloud darf höchstens 4 Sekunden dauern (ab 0.10.2; vorher wartete Home Assistant länger, die ATO gab auf und verband sich im Takt neu). Nach einem Fehlschlag wird die Cloud 60 Sekunden lang nicht versucht. Alle 2 Minuten wird geprüft, ob die Cloud zurück ist; dann verbindet sich die ATO neu über die Cloud. Der Notbetrieb ist mit einer echten ATO getestet (Befehle und Werte funktionieren, die App sieht die ATO in dieser Zeit nicht).

**Schalter „Cloud-Weiterleitung“ (ab 0.11.0):** Normal an. Aus: Home Assistant gibt nichts an die Cloud weiter und beantwortet die ATO nur selbst (Notbetrieb). Die Smart-Reef-App sieht die ATO dann nicht mehr; die ATO pumpt weiter und Home Assistant steuert sie weiter. Beim Umschalten verbindet sich die ATO neu. Die Einstellung bleibt nach einem Neustart erhalten. Zum Testen des Notbetriebs und wenn du die Cloud bewusst nicht nutzen willst.

**Schutz:** Eine Verbindung mit der Seriennummer eines aktiven Geräts von einer anderen Adresse wird abgelehnt (erst wenn die alte Verbindung 60 Sekunden still war, darf das Gerät mit neuer Adresse herein). Eine Verbindung ohne jede Meldung für 2 Minuten wird beendet.

**Ereignis und Warnung:** Das Ereignis „Nachfüllung“ löst bei jeder abgeschlossenen Nachfüllung aus (mit der Menge in mL), aber nicht beim Start. Das Ereignis „Meldung“ löst aus, wenn die ATO etwas schickt, das die Integration noch nicht kennt (z. B. „Maximale Nachfüllzeit überschritten“); die Rohmeldung steht in den Attributen `topic`, `subtopic` und `data`. Der Binärsensor „Wasserstand hoch“ ist an, wenn beide Level-Sensoren unter Wasser sind. Der Binärsensor „Behälter fast leer“ (unter 10 % laut Zähler) ist standardmäßig deaktiviert, weil der Zähler nur stimmt, wenn er in der Reef-Factory-App gepflegt wird.

Die Ports 442 und 444 (und für den Mini-DNS 53) müssen auf dem Home-Assistant-Host frei sein. Das Zertifikat wird selbst erzeugt und liegt im Konfigurationsordner unter `reef_factory/`.

Hinweis: Der Wert „Restmenge/Füllstand laut Zähler“ ist die Rechnung des Geräts, kein gemessener Wasserstand.

## Tests
`python -m unittest discover -s tests` für das Protokoll, `PYTHONPATH=. pytest` für die Home-Assistant-Tests (`pytest-homeassistant-custom-component`).

Lizenz: MIT. Protokollwissen zur Lampe teils aus dem Projekt reef-factory-local (MIT), siehe `THIRD_PARTY_LICENSE_reef-factory-local`.

## Releases
Beim Push auf `main` legt eine GitHub Action automatisch das Release `v<Version>` an, wenn es diese Version noch nicht gibt. Die Version steht in `custom_components/reef_factory/manifest.json`, die Beschreibung kommt aus dem passenden Abschnitt in `CHANGELOG.md`. Für eine neue Version also beide Dateien anpassen.

## Protokoll
Bei Problemen auf der Integrationsseite „Debug-Protokollierung aktivieren“ wählen, Fehler nachstellen und wieder deaktivieren; Home Assistant lädt dann das Protokoll als Datei herunter. Dauerhaft: in der `configuration.yaml` unter `logger:` `custom_components.reef_factory: debug` setzen. Im Protokoll stehen Seriennummern, Adressen, Meldungstypen und bei der ATO der Inhalt der Meldungen (Status, Befehle der App); Zugangs- und WLAN-Daten werden nie ausgegeben.

### Befehle der ATO herausfinden
Debug-Protokollierung aktivieren, in der Smart-Reef-App die gewünschte Aktion ausführen (z. B. manuell dosieren, Kalibrierung) und das Protokoll herunterladen. Die Zeilen `ATO-Meldung cloud …` sind Befehle der App an die ATO, `ATO-Meldung device …` die Antworten und der Status.

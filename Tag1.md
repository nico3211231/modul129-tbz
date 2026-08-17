# Aufgabe 1 – Netzwerkbasiskenntnisse

## 1. Was versteht man unter einer «logischen Adresse» und einer «physikalischen Adresse»?

Eine **logische Adresse** ist die IP-Adresse eines Gerätes, z. B. `192.168.1.20`. Sie kann geändert werden.

Eine **physikalische Adresse** ist die MAC-Adresse der Netzwerkkarte, z. B. `A4-B1-C1-12-34-56`.

---

## 2. Was bezweckt das auf einem PC ausgeführte arp-Kommando?

Mit `arp` kann man die ARP-Tabelle anschauen. Dort sieht man, welche IP-Adresse zu welcher MAC-Adresse gehört.

Beispiel: `arp -a`

---

## 3. Wo trägt man unter Windows den Hostnamen ein?

Der Hostname ist der Computername.

Man findet ihn unter:

**Einstellungen → System → Info → Diesen PC umbenennen**

Mit `hostname` kann man den aktuellen Hostnamen anzeigen.

---

## 4. Muss der Hostname einmalig sein?

Im gleichen Netzwerk sollte jeder Computer einen eigenen Hostnamen haben. Sonst kann es zu Problemen kommen.

---

## 5. Welche IPv4-Adressen können weltweit mehrmals vorkommen?

Private IPv4-Adressen können weltweit mehrmals vorkommen.

Die drei privaten Bereiche sind:

- `10.0.0.0 – 10.255.255.255`
- `172.16.0.0 – 172.31.255.255`
- `192.168.0.0 – 192.168.255.255`

---

## 6. Wo trägt man unter Windows den Defaultrouter ein?

Der Defaultrouter wird bei den Einstellungen der Netzwerkkarte als **Standardgateway** eingetragen.

Beispiel: `192.168.1.1`

---

## 7. Wozu dient der Windows-Befehl ncpa.cpl?

Mit `ncpa.cpl` öffnet man die Netzwerkverbindungen von Windows. Dort kann man die Netzwerkkarten und deren Einstellungen ändern.

---

## 8. Was bedeutet «Netzwerkparameter automatisch beziehen»? Welcher Dienst wird benötigt?

Der PC bekommt seine Netzwerkdaten automatisch.

Dazu gehören:

- IP-Adresse
- Subnetzmaske
- Standardgateway
- DNS-Server

Dafür wird **DHCP (Dynamic Host Configuration Protocol)** benötigt.

---

## 9. Mit welchem Windows-Kommando lässt sich eine dynamisch zugewiesene Adresse neu zuweisen?

Zuerst gibt man die aktuelle Adresse frei:

`ipconfig /release`

Danach fordert man eine neue Adresse an:

`ipconfig /renew`

---

## 10. Welche Geräte benötigen eine statische Einstellung der Netzwerkparameter?

Geräte, die immer unter der gleichen IP-Adresse erreichbar sein sollten, zum Beispiel:

- Server
- Drucker
- Router
- Firewalls
- NAS-Systeme

---

## 11. Nenne die drei IPv4-Bereiche für LANs.

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

---

## 12. Wie sind Netzwerkadresse und Broadcastadresse definiert?

Die **Netzwerkadresse** ist die erste Adresse eines Netzwerkes.

Die **Broadcastadresse** ist die letzte Adresse eines Netzwerkes.

Beispiel bei `192.168.1.0/24`:

- Netzwerkadresse: `192.168.1.0`
- Broadcastadresse: `192.168.1.255`

---

## 13. Muss der DNS-Server im selben Netz sein wie der PC?

Nein. Der DNS-Server kann sich auch in einem anderen Netzwerk oder im Internet befinden. Er muss für den PC einfach erreichbar sein.

---

## 14. Was bezweckt ein UNC-Pfad und wie ist dieser aufgebaut?

Mit einem UNC-Pfad kann man auf freigegebene Dateien und Ordner im Netzwerk zugreifen.

Beispiele:

`\\Servername\Freigabe`

`\\192.168.1.10\Daten`

---

## 15. Erkläre den Begriff «Kollisionsdomäne».

Eine Kollisionsdomäne ist ein Netzwerkbereich, in dem Datenübertragungen miteinander kollidieren können.

Bei einem Switch hat normalerweise jeder Port seine eigene Kollisionsdomäne.

---

## 16. PC1, PC2 und PC3 sind am gleichen Switch angeschlossen. Was funktioniert?

Gegeben:

- PC1: `10.0.1.15/24`
- PC2: `10.0.1.16/24`
- PC3: `10.0.2.27/24`

PC1 und PC2 können miteinander kommunizieren, weil sie im gleichen Netzwerk sind.

PC3 kann nicht direkt mit PC1 und PC2 kommunizieren, weil er in einem anderen Netzwerk ist.

Man könnte einen Router verwenden oder die IP-Einstellungen so anpassen, dass alle PCs im gleichen Netzwerk sind.

---

## 17. IP-Adresse 10.0.0.9 / Subnetzmaske 255.0.0.0

**Dezimal:**

- IP-Adresse: `10 | 0.0.9`
- Subnetzmaske: `255.0.0.0`

**Binär:**

- IP-Adresse: `00001010 | 00000000.00000000.00001001`
- Subnetzmaske: `11111111.00000000.00000000.00000000`

**Netz-ID:** `10`  
**Host-ID:** `0.0.9`

---

## 18. IP-Adresse 172.16.20.161 / Subnetzmaske 255.255.0.0

**Dezimal:**

- IP-Adresse: `172.16 | 20.161`
- Subnetzmaske: `255.255.0.0`

**Binär:**

- IP-Adresse: `10101100.00010000 | 00010100.10100001`
- Subnetzmaske: `11111111.11111111.00000000.00000000`

**Netz-ID:** `172.16`  
**Host-ID:** `20.161`

---

## 19. IP-Adresse 192.168.5.33 / Subnetzmaske 255.255.255.0

**Dezimal:**

- IP-Adresse: `192.168.5 | 33`
- Subnetzmaske: `255.255.255.0`

**Binär:**

- IP-Adresse: `11000000.10101000.00000101 | 00100001`
- Subnetzmaske: `11111111.11111111.11111111.00000000`

**Netz-ID:** `192.168.5`  
**Host-ID:** `33`

---

## 20. Welches ist die maximale Anzahl von PCs bei der Subnetzmaske 255.255.255.0?

`255.255.255.0` entspricht `/24`.

Es bleiben 8 Bits für Hosts übrig:

`2^8 = 256`

Netzwerkadresse und Broadcastadresse können nicht für PCs verwendet werden:

`256 - 2 = 254`

Es können also maximal **254 Geräte** in diesem Subnetz verwendet werden.

---

## 21. Was bedeutet die IP-Adresse 127.0.0.1?

`127.0.0.1` ist die **Loopback-Adresse**.

Sie zeigt auf den eigenen Computer und kann zum Testen der Netzwerkfunktionen verwendet werden.

**Richtige Antwort:** Loopback-Adresse

---

## 22. Erstelle den IP-Adressentwurf für ein Class-C-Netzwerk

- Subnetzmaske: `255.255.255.0`
- Default Gateway für PC1: `168.0.0.254`
- Default Gateway für PC2: `168.0.0.254`
- Default Gateway für PC3: `168.0.0.254`
- PC1 IP-Adresse: `168.0.0.1`
- PC2 IP-Adresse: `168.0.0.2`
- PC3 IP-Adresse: `168.0.0.3`
- RT1 LAN-seitige IP-Adresse: `168.0.0.254`

---

## 23. Mögliches Resultat von `ipconfig /all` bei PC1

- Host Name: `PC1`
- Description: `Intel(R) Ethernet Connection`
- Physical Address: `A4-B1-C1-12-34-56`
- DHCP Enabled: `No`
- IP Address: `168.0.0.1`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `168.0.0.254`
- DNS Server: `168.0.0.254`


# Aufgabe 2 – Netzwerkkartenverkehr abschätzen

## 1. Datendurchsatz für einen PC der Gruppe A

Es kommunizieren insgesamt **12 PCs** mit dem Server SRV2.

Rechnung:

`1000 Mbit/s ÷ 12 = 83.33 Mbit/s`

**Ergebnis: ca. 83.33 Mbit/s pro PC**

---

## 2. Datendurchsatz für einen PC der Gruppe A

Es kommunizieren insgesamt **22 PCs** mit dem Server SRV2.

Rechnung:

`1000 Mbit/s ÷ 22 = 45.45 Mbit/s`

**Ergebnis: ca. 45.45 Mbit/s pro PC**

---

## 3. Datendurchsatz für einen PC der Gruppe E

In der Gruppe E befinden sich **20 PCs**. Die Verbindung der PCs zum Switch ist auf **100 Mbit/s** begrenzt.

**Ergebnis: max. 100 Mbit/s pro PC**

---

## 4. Datendurchsatz für die PCs der Gruppe E

Von den 20 PCs der Gruppe E senden **19 PCs an SRV2** und **1 PC an SRV1**.

Die PCs sind jeweils mit **100 Mbit/s** am Switch angeschlossen. Die weiteren Verbindungen zu SRV1 und SRV2 haben **1000 Mbit/s**.

Da 19 PCs gleichzeitig zu SRV2 senden:

`1000 Mbit/s ÷ 19 = 52.63 Mbit/s`

**Ergebnis:**

- 19 PCs Richtung SRV2: **ca. 52.63 Mbit/s pro PC**
- 1 PC Richtung SRV1: **100 Mbit/s**

---

## 5. Datendurchsatz für einen PC der Gruppe B

Insgesamt kommunizieren **29 PCs** mit SRV1:

- Gruppe A: 5 PCs
- Gruppe B: 4 PCs
- Gruppe E: 20 PCs

Die 20 PCs der Gruppe E können zusammen maximal **1000 Mbit/s** übertragen. Dadurch ist die Verbindung zwischen Switch-5 und Switch-2 ausgelastet.

Die Daten von Gruppe E müssen zusammen mit Gruppe A und B über die **1000-Mbit/s-Verbindung zu SRV1**.

Bei gleichmässiger Aufteilung:

`1000 Mbit/s ÷ 29 = 34.48 Mbit/s`

**Ergebnis: ca. 34.48 Mbit/s pro PC der Gruppe B**
---
title: "SA650"
linkTitle: "SA650"
weight: 15
description: >
  Umbauanleitung für deinen YardForce SA650 mit Trägerplatine ab Version 1.2.0
---


{{% alert title="Nur für Trägerplatinen ab 1.2.0!" color="warning" %}}
Diese Anleitung gilt ausschließlich für **Trägerplatinen ab Version 1.2.0**!<br>
![Erkennungsmerkmale der Trägerplatine v1.2.0](../carrierboard_version_v1.2.0.jpg)<br>
{{% /alert %}}


## Voraussetzungen

### Benötigte Gegenstände:
- **YardForce SA650**
- **Open Mower Mainboard** mit allen Modulen installiert (xCore, CM4, GPS, 3x ESCs)
- **Eine Möglichkeit, deine GPS-Antenne zu befestigen** (und das Kabel zu verlegen, Bilder/Beispiele gesucht!)
- Wenn du den Originallautsprecher weiter nutzen willst, brauchst du den passenden Stecker und das passende Werkzeug.

### Benötigtes Werkzeug:
- **Handelsübliche Schraubendreher** für die Demontage und Montage.
- **(optional aber nützlich) Seitenschneider** um einige der Kabelbinder um die Kabel zum Mainboard zu entfernen.

## Schritt 2.4.1: Roboter zerlegen

Zerlege zuerst den Roboter. Sei vorsichtig mit der orangefarbenen Klappe: Sie ist ziemlich empfindlich, und sie zu reparieren ist ein ziemliches Gefrickel.

### Begrenzungskabelsensor abstecken

Schließ die orangefarbene Klappe und leg den Mäher auf den Rücken. Der Begrenzungskabelsensor und die Hebesensoren sind über zwei Kabel mit dem Inneren verbunden. Steck sie vorübergehend ab. Heb den Begrenzungskabelsensor gut auf, du schließt ihn später wieder an.

{{< image-gallery gallery_dir="images/disassemble-mower/disconnect-perimeter-sensor" >}}


### Außengehäuse abnehmen

Entferne die vier großen Schrauben und heb den Korpus heraus. Leg Gehäuse, Begrenzungskabelsensor und Schrauben erst einmal zur Seite.

{{< image-gallery gallery_dir="images/disassemble-mower/remove-outer-shell" >}}


### Deckel abnehmen

Stell den Korpus auf die Räder und die Schnitthöhe auf das Minimum (20MIN). Zieh den Einstellknopf gerade nach oben ab. Entferne die 13 Schrauben, heb den Deckel vorsichtig an und klapp ihn nach rechts. Zieh das Flachbandkabel ab und leg den Deckel vorerst zur Seite.

{{< image-gallery gallery_dir="images/disassemble-mower/remove-the-cover" >}}


### Mainboard abstecken

Zieh alle Kabel vom Mainboard ab und entferne die vier Schrauben (eine ist im Bild hinter dem großen Stecker versteckt). Es kann einfacher gehen, wenn du ein paar Kabelbinder an den Kabelbäumen aufschneidest. Nimm dann das Mainboard heraus.

{{< image-gallery gallery_dir="images/disassemble-mower/unplug-the-mainboard" >}}


## Schritt 2.4.2: Vorbereitungen

{{< tabpane text=true >}}
{{% tab header="**Wähle deine Variante**:" disabled=true /%}}

{{% tab header="Witmotion UM9xx/ByNav-Mxx" text=true %}}

### Witmotion-GPS-Modul einbauen

<img class="special-img-class" style="width:50%" src="./images/WTRTK-GPS.jpg" />

Setz das GPS-Modul Witmotion UM9xx oder ByNav Mxx ein und schließ das mitgelieferte Witmotion-Pigtail-Kabel an, wie im Foto gezeigt.

{{% /tab %}}


{{% tab header="Ardusimple RTK2B" text=true %}}

### Ardusimple-GPS-Modul einbauen

<!-- Raw HTML instead of the alert shortcode: that shortcode indents its body by 4
     spaces, which the enclosing tab re-parses as a code block. -->
<div class="alert alert-info" role="alert">
<h4 class="alert-heading">Fotos gesucht</h4>
Wir haben derzeit keine Fotos des montierten Ardusimple. Wenn du eins eingebaut hast, teil deine Fotos bitte auf 
<a href="https://discord.gg/jE7QNaSxW7">Discord</a>, damit wir diese Anleitung ergänzen können.
</div>

{{% /tab %}}

{{< /tabpane >}}


## Schritt 2.4.3: OpenMower-Elektronik einbauen

Jetzt baust du das OpenMower-Mainboard und den vorbereiteten GPS-Antennenhalter ein.
- Setz das Mainboard genauso in den Mäher ein, wie die Originalplatine saß.
- Bau die GPS-Antenne ein und verleg ihr Kabel.
- Schließ alle Kabel an.


**Die Anschlüsse:**
1. Mähmotorsensor
2. Hauptmotorverbinder (Fahrmotoren, Mähmotoren, Sensoren)
3. Stromstecker
4. Ladekontakte
5. USB-Stecker am Heck des Roboters (nicht zwingend notwendig)
6. OEM CoverUI-Platine (Not-Aus-Sensoren, Regensensor, LEDs, Schalter)
7. GPS-Antenne
8. Kabel des Begrenzungskabelsensors (benötigt für die Hebesensoren und die Stopptaste)
9. Stecker der hinteren Stopptaste

![Anschlüsse am Mainboard](images/MainboardConnections.jpg)

## Schritt 2.4.4: Externe WLAN-Antenne einbauen (optional)

Wenn du für besseren Empfang eine externe WLAN-Antenne einbaust, teil bitte Fotos davon.

## Schritt 2.4.5: Erster Start

Jetzt schaltest du den Roboter zum ersten Mal ein, mit dem Schalter auf der Rückseite.

{{% alert title="Warnung" color="warning" %}}
Wenn du etwas Ungewöhnliches siehst oder riechst, schalte **sofort** aus!

Das umfasst u.a.:
- Rauch/Feuer
- Geruch nach heißer Elektronik
- durchgebrannte Sicherungen

Diese Liste ist **nicht** vollständig!
{{% /alert %}}

Manche Akkupacks mögen den Startstrom nicht und schalten sich sofort ab. Schalte dann einfach aus und wieder ein, beim zweiten Mal sollte es klappen (*"Have you tried turning it off and on again?"*).

Nach dem Einschalten sollten LEDs auf den ESCs, der GPS- und der xCore-Platine und dem Mainboard anfangen zu blinken. 
**Lass den Mäher mindestens fünf Minuten eingeschaltet, damit das CM4 vollständig hochfährt. Beim ersten Start richtet es sich selbst ein.**

{{% alert title="Info" color="info" %}}
Stell den Mäher am besten in die Ladestation, damit der Akku nicht leerläuft.

Geladen wird der Akku in diesem Zustand noch nicht, weil auf dem Core-Board die passende Firmware fehlt. Die Spannung der Ladestation versorgt aber die Elektronik, sodass der Akku nicht leerläuft.
{{% /alert %}}

Sieht alles gut aus, geht es weiter mit der [Einrichtung der Software]({{< relref "/docs/step-by-step/3-software-setup" >}}).

Andernfalls **hör hier auf und frag auf dem Discord-Server um Hilfe**.

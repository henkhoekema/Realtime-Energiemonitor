# Realtime Energiestroommonitor voor Home Assistant

<p align="center">
  <img src="Energie Import (afname van net).png" width="500">
  <br>
</p>

<p align="center">
  <img src="Energie Export (leveren aan het net).png" width="500">
  <br>
</p>

<p align="center">
  <img src="Energie Neutraal.png" width="500">
  <br>
</p>

<p align="center">
  <img src="Sensor niet beschikbaar.png" width="500">
  <br>
  <em>Vier mogelijke toestanden van de kaart.</em>
</p>

## Wat is het?

Met deze dashboardkaart kun je realtime zien hoeveel elektriciteit je woning op dat moment van het elektriciteitsnet afneemt of juist teruglevert.
De kaart maakt gebruik van de actuele vermogensmeting van een HomeWizard P1-meter. Aan de hand van het gemeten vermogen bepaalt Home Assistant automatisch de richting van de energiestroom.

De informatie wordt overzichtelijk weergegeven met:
- Dynamische teksten die de actuele energiestatus beschrijven.
- Bijpassende iconen en kleuren.
- Een badge met een extra statusindicator.
- Een pulserende animatie bij energie-import en energie-export.
- Het actuele vermogen in Watt.

## Hoe werkt het?

De basis van deze kaart is de volgende sensor:

`sensor.p1_meter_5c2faf065e82_active_power`

Deze sensor levert het actuele elektrische vermogen dat via de P1-meter wordt gemeten.

De template gebruikt drie mogelijke situaties:

| Gemeten vermogen | Toestand |
|---|---|
| Groter dan +25 W | Energie-import |
| Kleiner dan -25 W | Energie-export |
| Tussen -25 W en +25 W | Energie-neutraal |

De kaart reageert automatisch op de actuele meetwaarde.

**Energie-import (rood)**

Wanneer het vermogen hoger is dan +25 W, neemt de woning elektriciteit af van het elektriciteitsnet. De kaart toont de tekst 'Energie Import (afname van net)', het importicoon en een rode kleur.

**Energie-export (groen)**

Wanneer het vermogen lager is dan -25 W, levert de woning elektriciteit terug aan het elektriciteitsnet. De kaart toont de tekst 'Energie Export (leveren aan het net)', het exporticoon en een groene kleur.
De negatieve meetwaarde wordt als positief vermogen weergegeven, zodat de hoeveelheid teruggeleverde elektriciteit gemakkelijk afleesbaar is.

**Energie-neutraal (grijs)**

Wanneer het gemeten vermogen tussen -25 W en +25 W ligt, wordt de situatie als energie-neutraal weergegeven.
De kaart toont een grijs bliksemschichticoon en de tekst 'Energie Neutraal'.

**Sensor niet beschikbaar**

Wanneer de sensor geen geldige meetgegevens levert, toont de kaart een waarschuwing met de tekst 'Sensor niet beschikbaar'. De kleur en het waarschuwingsicoon worden eveneens aangepast.

## Dynamische animaties en kleurweergave

Om de actuele energiestroom sneller herkenbaar te maken, gebruikt de kaart een pulserende animatie rond het icoon.

- **Rood:** bij energie-import pulseert het icoon rood.
- **Groen:** bij energie-export pulseert het icoon groen.
- **Grijs:** bij een neutrale energiestatus is er geen animatie.
- **Grijs:** bij een niet-beschikbare sensor wordt een waarschuwingsicoon getoond zonder animatie.

Ook de primaire en secundaire tekstkleur worden automatisch aangepast aan de actuele energiestatus.
Hierdoor is de energierichting niet alleen aan de tekst en het icoon te herkennen, maar ook aan de visuele weergave.

## Waarom is dit handig?

Bij een woning met zonnepanelen, een thuisaccu of een dynamisch energiecontract is het interessant om te weten wat er op ieder moment met de elektriciteit gebeurt.

Met deze kaart kun je bijvoorbeeld direct zien:

- Of je woning elektriciteit van het net afneemt.
- Of je zonnepanelen voldoende elektriciteit produceren voor het actuele verbruik.
- Of je een energieoverschot teruglevert aan het elektriciteitsnet.
- Wanneer je woning vrijwel geen netto elektriciteit uitwisselt met het net.

De kleuren en animaties maken de actuele energiestatus bovendien in één oogopslag herkenbaar.

## Wat kun je ermee?

De kaart is vooral geschikt als onderdeel van een energie-dashboard in Home Assistant.

Je kunt hem bijvoorbeeld combineren met:

- Een kaart met het actuele zonnepaneelvermogen.
- Een kaart met het totale huishoudelijke elektriciteitsverbruik.
- Een kaart met de laadstatus en het vermogen van een thuisaccu.
- Grafieken met het dagelijkse en maandelijkse energieverbruik.

Zo ontstaat een overzichtelijk dashboard waarmee je niet alleen het energieverbruik kunt volgen, maar ook direct inzicht krijgt in de actuele energiestromen van je woning.

## Benodigdheden

Voor deze kaart heb je de volgende onderdelen nodig:

- Mushroom Cards.
- Card Mod.

De gebruikte sensor moet positieve waarden voor netafname en negatieve waarden voor teruglevering leveren.
De kaart hanteert een instelbare grens in de template van -25 W en +25 W. Deze waarden zijn rechtstreeks in de YAML aan te passen.

De kaart toont het netto vermogen dat via de P1-meter wordt gemeten. Er wordt geen afzonderlijk onderscheid gemaakt tussen de energieproductie van zonnepanelen, het verbruik van huishoudelijke apparaten of de eventuele bijdrage van een thuisaccu.

## Licentie

Dit project is beschikbaar onder de Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

Je mag dit project gratis gebruiken, kopiëren, aanpassen en delen, mits je Henk Hoekema als oorspronkelijke maker vermeldt.

Commercieel gebruik is niet toegestaan zonder voorafgaande schriftelijke toestemming.

Licentievoorwaarden:  
https://creativecommons.org/licenses/by-nc/4.0/

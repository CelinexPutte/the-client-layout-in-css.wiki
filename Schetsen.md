# Basis grid

![basic-layout-grid](https://user-images.githubusercontent.com/112859814/193560276-34500e38-c411-484b-91bf-5ef3602d2bc2.jpg)

Eigenlijk heb ik voor alle grids dezelfde methode gebruikt. Eerst zet ik op de body: `display: grid;`. Vervolgens maak ik de layout door `grid-template-columns` en `grid-template-rows` te gebruiken. Deze definieer ik door te werken met de eenheid fr.

Daarna gebruik ik `grid-template-areas` en `grid-area` om de posities te bepalen.

Als laatste heb ik nog wat met de marge voor de opmaak gedaan, zodat het op het voorbeeld lijkt.

De directe linkjes vind je hieronder:

## Grid 1
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-1.html
## Grid 2
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-2.html
## Grid 3
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-3.html
## Grid 4
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-4.html
## Grid 5
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-5.html
## Grid 6
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-6.html
## Grid 7
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-7.html
## Grid 8
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-8.html
## Grid 9
https://celinexputte.github.io/the-client-layout-in-css/src/basic/basic-layout-9.html


# Advanced grid

![advanced-layout-grid](https://user-images.githubusercontent.com/112859814/193790287-0fd9c784-d6f9-4777-813f-6db639a4c42f.jpg)

## Grid 1

Door te werken met 3 kolommen, kon ik de blokken goed positioneren.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-1.html

## Grid 2

Ik heb gewerkt met 5 rijen. De `header` en `nav` staan beide in de 2e rij. Echter heb ik ze nu dezelfde `grid-area` naam gegeven zodat ze over elkaar lagen. Vervolgens heb ik de `nav` met `transform: rotate(25deg)` bewerkt en de `header` met `transform: rotate(-25deg)`. Ook heb ik de `nav` een `z-index: 2` en de `header` een `z-index: 1` gegeven.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-2.html

## Grid 3

Bij deze heb ik voor het eerst gewerkt met `<row-start> / <column-start> / <row-end> / <column-end>`. Dit was best een uitdaging, dus ik heb de site van CSS tricks gebruikt. Uiteindelijk is het gelukt in combinatie met de `z-index`.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-3.html

## Grid 4

Hierbij had ik wat hulp nodig. Ik heb de site https://bennettfeely.com/clippy/ gebruikt om de vormen te maken. Na een beetje spelen met de getallen, is het gelukt om het grid te maken. Ik heb 3 rijen gemaakt hiervoor. Als laatste heb ik de `gap` groter gemaakt om de witruimtes gelijk te maken.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-4.html

## Grid 5

Op elke lijn heb ik een rij/kolom gezet. Door vervolgens met de `z-index` te werken kon ik de blokken over elkaar heen laten plaatsen.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-5.html

## Grid 6

Ook nu heb ik weer op elke lijn een rij/kolom gezet. De `nav` en de `header` hebben een hogere `z-index` gekregen. Vervolgens heb ik bij de `main` de `margin-bottom` aangepast en bij de `footer` de `margin-top`. Bij het testen zag ik dat de `header` veel te groot was. Nadat ik de `font-size` kleiner had gemaakt, werkte het wel.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-6.html

## Grid 7

Ik kwam niet uit met de lijnen als ik de `nav` en `footer` ging draaien. Uiteindelijk heb ik dus weer `clip-path` gebruikt om er ruitjes van te maken. Met `z-index` heb ik ze weer over elkaar heen gezet.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-7.html

## Grid 8

Met `clip-path` heb ik de aparte `header` en de `footer` vorm gegeven. Vervolgens heb ik op de `main` een margin gezet zodat er een witte rand omheen kwam.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-8.html

## Grid 9

Eerst heb ik met `clip-path` de cirkels gemaakt. Dit bleek niet de juiste optie te zijn. Uiteindelijk heb ik met `border-radius` gewerkt en vervolgens de tekst gecentreerd.

https://celinexputte.github.io/the-client-layout-in-css/src/advanced/advanced-layout-9.html
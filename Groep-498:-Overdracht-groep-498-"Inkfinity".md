# Groep 498-Inkfinity

Op deze pagina zal beschreven worden wat de status is van het huidige project, waar je de benodigde informatie kan vinden, eventuele methodes die nog (verder) onderzocht kunnen worden en contact informatie van de vorige projectgroep. Indien er iets niet duidelijk is kan hierover contact worden opgenomen.

## De Opdracht

Wij hebben als groep de opdracht gekregen om een e-ink display te integreren op de achterkant van de Fairphone 4. Wij hebben als groep gekozen om de [3.7 inch display van Pervasive Displays](https://www.pervasivedisplays.com/product/3-70-e-ink-displays/) te gebruiken. Hiervan hebben we twee varianten besteld. Een met touch en een met fast update, beide monochrome. 

## De onderzochte methodes

Om dit display vanuit de telefoon aan te sturen hebben we eerst een onderzoek gedaan naar de mogelijke aansluitmethodes. Hieruit kwamen we op vier mogelijke aansluitopties:

1. De SD card slot gebruiken. De SD card standaard ondersteunt als basis communicatieprotocol SPI. Deze wordt ook ondersteunt in de linux kernel. De voordelen hiervan zijn dat de gebruiker de display kan installeren zonder iets te solderen aan de telefoon. Voor de installatie hoeft dan namelijk alleen de achterkant eraf gehaald te worden en de display  kan worden aangesloten via een speciale SD card vormige connector in de SD card slot. Helaas kwamen wij tijdens het implementeren/onderzoeken van deze optier erachter dat de SD card driver proprietary drivers zijn, waardoor we ze niet kunnen aanpassen. Hierdoor is het heel lastig/onmogelijk het SPI protocol te gebruiken om direct data over deze databus te sturen.
2. De UART port gebruiken om berichten te versturen. Dit is zeker een optie, alleen het vereist de gebruiken wel om het display aan de UART port te solderen. Hiernaast krijg je als gebruiker permanent een melding in beeld dat debugging mode enabled is. Dit komt omdat de UART port als debugging port wordt gebruikt. Dit zal waarschijnlijk wel uit te zetten zijn, maar is zeker niet netjes.
3. De derde optie is om een i2c bus te vinden, en de display daaraan vast te hangen. Dit kan als je het goed aanpakt ook relatief eenvoudig voor de gebruiker zijn. Ook heeft het als voordeel dat i2c een bekende standaard is en i2c makkelijk aan te sturen is vanuit de telefoon (linux kernel) zelf.
4. De usb port hijacken. Dit was de laatste optie die we onderzocht hebben. Het grootste nadeel hiervan is zoals de naam het zegt het “hijacken” van de usb port. Als je geen splitter toevoegt dan kan je de usb port niet meer kan gebruiken waardoor je dus ook niet meer kan opladen. Een splitter toevoegen zorgt er wel voor dat er extra dingen geïmplementeerd moeten worden.

Uiteindelijk hebben wij gekozen voor de derde optie. Meer informatie hierover vindt je op [deze wiki pagina.](https://github.com/SailfishOS-for-the-fairphone-4/getting_started/wiki/Groep-498%3A-I2C-op-de-Fairphone-4).

Met de gekozen methode, I2C bus, kan niet direct het display aangestuurd worden. Dit komt door dat het display gebruik maakt van een SPI bus voor de data die op het scherm en een I2C bus voor de touchscreendata. Om dit alles aan te kunnen sturen vanuit één I2C bus moet er een microcontroller geplaats worden die de communicatie tussen de telefoon en het display & touchscreen regelt. Hiervoor hebben wij de Raspberry Pi Pico (RP2040) gekozen. Meer informatie hierover is terug te vinden in het verantwoordingsdocument van Coen Cuppen / Jordan Ramirez. [V7-20231206 - Verantwoordingsdocument Jordan Ramirez.pdf](./files/groep-498/Verantwoordingsdocument%20Jordan%20Ramirez.pdf)


De I2C bus van de Fairphone werkt op 1.8V. De microcontroller werkt op 3.3V. Hierdoor kan je deze twee niet direct op elkaar aansluiten, hiervoor hebben wij een PCB ontworpen en besteld die ervoor zorgt dat het spanningsniveau aangepast wordt (level-shift), en dat dit bi-directional I2C kan level shiften.Hiernaast zit er op de PCB ook een DC-DC converter die van 3.3V, 1.8V maakt, deze wordt gebruikt om de 1.8V kant juist te regelen. Deze spanning kunnen we nog niet uit de telefoon halen. 
Hiernaast hebben wij ook een interposer ontworpen. Wat dit doet is eigenlijk heel simpel. Omdat de I2C bus op een connector zit en de pinnen veel te klein zijn om te solderen zorgt de interposer ervoor dat de I2C bus beschikbaar gemaakt wordt op wel soldeerbare (grotere) pads/pinnen. Dit doet hij door simpelweg alle pinnen door te sluizen van boven naar beneden en daarnaast de pinnen die nodig zijn aan de zijkant beschikbaar te maken. De interposer maakt gebruik van een connector die volledig symmetrisch is, hierdoor is het mogelijk deze verkeert aan te sluiten. Voor het plaatsen kan het ontwerp in KiCad als hulpmiddel fungeren. Op de interposer bevindt zich een kleine markering die aangeeft welk punt links boven georiënteerd moet zijn. Zie de volgende afbeelding voor een juist geplaatste interposer.

![image](https://github.com/SailfishOS-for-the-fairphone-4/getting_started/assets/4376281/93096d7d-f2b2-47d3-bf9b-5912fd68e7a5)

> [!WARNING]  
> Voordat de interposer aangesloten wordt, de batterij verwijderen en de oriëntatie controleren.

Voor meer informatie over de interposer kan je [hier naartoe](https://github.com/SailfishOS-for-the-fairphone-4/FP4-J4501-Interposer). Hier bevinden zicht de KiCad files van de interposer. 

Voor meer informatie over de I2C level shifter moet je [hier naartoe](https://github.com/SailfishOS-for-the-fairphone-4/i2c-level-shifter). Ook hier staan de kicad schema en extra informatie.

Hiernaast is er ook nog een onderzoek gedaan naar het versturen van de notificatie data vanuit SailfishOS naar de microcontroller. ( TODO: og verhaal schijven samen met Stijn).

## Wat kan er nog verder onderzocht worden

Als eerste kan er indien gewenst vanuit de opdrachtgever naar de SD card driver/SPI verder gekeken worden. Omdat dit ervoor zorgt dat de gebruiker niks hoeft te solderen en het makkelijk te instaleren is. Daarentegen als de I2C methode goed ontwikkeld wordt zoals beschreven in het laatste punt is hier meer tijd in steken nutteloos.

Hiernaast moet er ook nog gekeken worden naar hoe je de display stroom gaat geven vanuit de telefoon zelf. Op dit moment doen wij dat namelijk met een externe voeding, alleen dit is natuurlijk niet hoe een gebruiker dit zou willen gebruiken. Op de interposer is er een voedingspin beschikbaar gemaakt vanuit de telefoon, deze is 2.8V. Het probleem met deze voeding is dat deze niet standaard aan staat. Deze regulator is beshcikbaar vanuit de Qualcomm hardware en lijkt aangestuurd te worden vanuit een proprietary driver. Deze chip bevindt zich waarschijnlijk op één van de aangesloten I2C bussen, dit is gevonden in één van de Device Tree files die gebruikt worden voor de FP4. Mogelijk kan achterhaald worden hoe deze 2.8V aangezet kan worden, dan is het mogelijk deze voeding te gebruiken om de rest van het systeem te voeden. Wel moet er rekening gehouden worden met de hoeveelheid stroom die gebruikt gaat worden en wat deze 2.8V voeding mogelijk kan leveren. Omdat we niet weten wat deze voeding precies doet kunnen we niet zeggen hoeveel stroom deze kan leveren, mogelijk zitten hier limitaties in.

Ook kan er nog gekeken worden naar de ontwikkeling van een zelf ontworpen backplate waarin de display samen met de extra componenten geïntegreerd in zijn.

Als laatste kan er nog gekeken worden naar het ontwikkelen van een PCB, waar de interposer, I2C level shifter en de microcontroller in geïntegreerd zijn met eventueel een aansluiting voor de display.

## Hardware

Voor de opdracht hebben we 2 Fairphone 4 gebruikt. 1 daarvan heeft alleen geen UART port meer maar voor de rest is het een normale Fairphone 4. De andere die wij gebruikt hebben bevat alle nodige componenten. Dit bestaat uit de Fairphone 4 zelf, de interposer, I2C converter board, de E-ink diplay, display driver en als laatste de RPI2040 microcontroller. 

De hardware zal te vinden zijn in de opslag kast Alpha. Mocht het daar niet liggen contacteer Hugo Helder.

## Contact gegevens

Mocht er nog extra informatie nodig zijn of iets onduidelijk zijn mogen jullie de volgende personen contacteren:
| Student        | Discord         | Mail                          | Nummer      |
|----------------|-----------------|-------------------------------|-------------|
| Daan Smienk    | @Mighty_Pig     | <daan.smienk@student.hu.nl>   | 06 26294067 |
| Jordan Ramirez | @JordanRamirez. | <jordan.ramirez@student.hu.nl>| -           |

## Verantwoordings documenten

Tijdens de eerste 4 sprints zijn de gemaakte keuzes beschreven in een verantwoordings document. Deze zijn per persoon hieronder te vinden:
| Verantwoordings document                                                             |
|--------------------------------------------------------------------------------------|
| [Daan Smienk](./files/groep-498/Verantwoordingsdocument%20Daan%20Smienk.pdf)         |
| [Jordan Ramirez](./files/groep-498/Verantwoordingsdocument%20Jordan%20Ramirez.pdf)   |
| [Coen Cuppen](./files/groep-498/Verantwoordingsdocument%20Coen%20Cuppen.pdf)         |
| [Kyrill Westdorp](./files/groep-498/Verantwoordingsdocument%20Kyrill%20Westdorp.pdf) |
| [Stijn Lukken](./files/groep-498/Verantwoordingsdocument%20Stijn%20Lukken.pdf)       |



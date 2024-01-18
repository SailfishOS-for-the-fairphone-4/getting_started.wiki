# Groep 498-Inkfinity

Op deze pagina zal beschreven worden wat de status is van het huidige project, waar je de benodige informatie kan vinden, eventuele methodes die nog (verder) onderzocht kunnen worden en contact informatie van het vorige groepje indien er iets niet duidelijk is over het status van het project.

## De Opdracht

Wij hadden als groep de opdracht gekregen om een e-ink display te integreren op de achterkant van de Fairphone 4. Wij hebben als groep gekozen om de [3.7 inch display van Pervasive](https://www.pervasivedisplays.com/product/3-70-e-ink-displays/) te gebruiken. Hiervan hebben we 2 varianten. 1 tje met touch en 1tje met fast update, beide monochrome. 

## De onderzochte methodes

Om deze display vanuit de telefoon aan te sturen hebben kwamen we na onderzoek uit op 4 mogelijk heden:

1. De sd card reader slot gebruiken. Deze ondersteunt namelijk heel diep in de kernel spi. De voordelen hiervan is dus dat de gebruiker de display zonder solderen kan instaleren. Hij hoeft dan namelijk alleen de achterkant eraf te halen en de display in de sd card slot te doen. Helaas kwamen wij tijdens het proberen te implementeren hiervan achter dat de sd card driver hoogwaarschijnlijk proprietary drivers zijn, waardoor we ze niet kunnen aanpassen.
2. De uart port gebruiken om berichten te versturen. Dit is zeker een optie, alleen het veruist de gebruiken wel om de display aan de uart port te solderen. Hiernaast krijg je als gebruiker permanent een melding in beeld dat debuging mode enabled is. Dit komt omdat de uart port als debuging port wordt gebruikt. Dit zal waarschijnlijk wel uit te zetten zijn, maar is zeker niet netjes.
3. De derde optie is om een i2c bus te vinden, en de display daaraan vast te hangen. Dit kan als je het goed aanpak ook relatief eenvouding voor de gebruiker zijn. Ook heeft het als voordeel dat i2c een bekende standaard is en i2c makkelijk aan te sturen is vanuit de telefoon zelf.
4. De usb port hijacken. Dit was de laatste optie die we onderzocht hadden. Het grootste nadeel hiervan is zoals de naam het zegt je highjackt de usb port waardoor, als je geen splitter toevoegt, je de usb port niet meer kan gebruiken waardoor je dus niet meer kan opladen. Een splitter toevoegen zorgt er wel weer voor voor extra dingen die geimplementeerd moeten worden.

Uiteindelijk hebben wij gekozen voor de derde optie. Meer informatie hierover vindt je op [deze wiki pagina.](https://github.com/SailfishOS-for-the-fairphone-4/getting_started/wiki/Groep-498%3A-I2C-op-de-Fairphone-4).

Hiernaast voor het aansturen van de display heb je een microcontroller nodig. Hiervoor hebben wij de Raspberry Pi Pico gekozen. Meer informatie hierover is terug te vinden in het verantwoordings document van Coen Cuppen / Jordan Ramirez. [V7-20231206 - Verantwoordingsdocument - Jordan Ramirez.pdf](https://github.com/SailfishOS-for-the-fairphone-4/getting_started/files/13974745/V7-20231206.-.Verantwoordingsdocument.-.Jordan.Ramirez.pdf)


De i2c bus van de Fairphone werkt op 1.8V. De microcontroller werkt op 3.3V. Hierdoor kan je deze twee niet direct op elkaar aansluiten, hiervoor hebben wij een PCB ontworpen en besteld die ervoor zorgt met een bi-directional i2c converter dat dit mogelijk wordt. Hiernaast zit er op de PCB ook een converter op die van 3.3V, 1.8V maakt. Hiernaast hebben wij ook een interposer ontworpen. Wat dit doet is eigenlijk heel simpel. Omdat de i2c bus op een connector zit en de pinnen veel te klein zijn om te solderen zorgt de interposer ervoor dat die de i2c bus beschikbaar maakt op (grotere) wel soldeerbare pinnen. Dit doet hij door simpelweg alle pinnen door te sluizen van boven naar beneden en daarnaast de pinnen die nodig zijn aan de zijkant beschikbaar te maken. 

Voor meer informatie over de interposer kan je [hier naartoe](https://github.com/SailfishOS-for-the-fairphone-4/FP4-J4501-Interposer). Hier bevindt de kicad files van de interposer en ook meer uitleg erover. 

Voor meer informatie over de I2C level shifter moet je [hier naartoe](https://github.com/SailfishOS-for-the-fairphone-4/i2c-level-shifter). Ook hier staan de kicad schema en extra informatie.

Hiernaast is er ook nog een onderzoek gedaan naar het versturen van de notificatie data vanuit SailfishOS naar de microcontroller. ( TODO: og verhaal schijven samen met Stijn).

## Wat kan er nog verder onderzocht worden

Als eerste kan er indien gewenst vanuit de opdracht gever naar de sd card driver/spi. Omdat dit ervoor zorgt dat de gebruiker niks hoeft te solderen en het makkelijk te instaleren is. Daarintegen als de i2c methode goed ontwikkeld wordt zoals beschreven in de laatste punt is hier meer tijd in steken nuteloos.

Hiernaast moet er ook nog gekeken worden naar hoe je de display stroom gaat geven vanuit de telefoon zelf. Op dit moment doen wij dat namelijk met een externe voeding, alleen dit is natuurlijk niet hoe een gebruiker dit zou willen gebruiken.

Ook kan er nog gekeken worden naar de ontwikkeling van een zelf ontworpen backplate waarin de display samen met de extra componenten geintegreerd in zijn.

Als laatste kan er nog gegeken worden naar het ontwikkelen van een PCB, waar de interposer, bi-directional i2c en de microcontroller in geintegreerd zijn met eventueel een aansluiting voor de display.

## Hardware

Voor de opdracht hebben we 2 Fairphone 4 gebruikt. 1 daarvan heeft alleen geen UART port meer maar voor de rest is het een normale Fairphone 4. De andere die wij gebruikt hebben bevat alle nodige componenten. Dit bestaat uit de Fairphone 4 zelf, de interposer, I2C converter board, de E-ink diplay, display driver en als laatste de RPI2040 microcontroller. 

De hardware zal te vinden zijn in de opslag kast Alpha. Mocht het daar niet liggen contacteer Hugo Helder.

## Contact gegevens

Mocht er nog extra informatie nodig zijn of iets onduidelijk zijn mogen jullie de volgende personen contacteren:
| Student     | Discord     | Mail                       | Nummer        |
|-------------|-------------|----------------------------|---------------|
| Daan Smienk | @Mighty_Pig | <daansmienk10@gmail.com>   | 06 26294067   |
|             |             |                            |               |
|             |             |                            |               |



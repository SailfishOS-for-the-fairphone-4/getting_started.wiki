# HAL & Drivers

Sailfish OS maakt gebruik van de [HAL (Hardware Abstraction Layer)](https://source.android.com/docs/core/architecture/hal) om gebruik te maken van de drivers die meegeleverd worden door de fabrikant. Deze drivers worden voornamelijk gebruikt voor Qualcom hardware (Bluetooth, Camera/Multimedia, Graphics, etc...). Daarnaast maakt SailfishOS ook gebruik van linux drivers die in de kernel beschikbaar (vanuit [AOSP](https://source.android.com/)), zo wordt er voor de nfc de `st21nf` driver gebruikt. Deze drivers worden direct vanuit linux ingeladen en zijn volledig beschikbaar. De drivers die gebruikt worden voor verschillende stukken hardware zijn terug te vinden in de [Call Chains beschrijving.](https://docs.sailfishos.org/Reference/Architecture/#call-chains)

De architectuur van deze lagen is terug te vinden op de [SailfishOS Architecture pagina.](https://docs.sailfishos.org/Reference/Architecture/)

![image](https://github.com/SailfishOS-for-the-fairphone-4/getting_started/assets/4376281/47113226-1d20-4fcf-b471-3987e22d82af)

# Linux Device Tree

De device tree beschrijft welke hardware beschikbaar is voor linux. Voor de FairPhone 4 (FP4) bevinden deze zich op de volgende path

```Shell
~/android/lineage/kernel/fairphone/sm7225/arch/arm64/boot/dts/vendor/qcom/lagoon.dts
```
De dts file bevat alleen een include naar lagoon.dtsi, in deze file staan de daardwerkelijke beschrijvingen van de hardware.

# SD kaart interface

De SD kaart interface wordt beschreven in de device tree include file lagoon.dtsi als sdhc_2 en maakt gebruik van de sdhci-msm-v5 driver. Deze driver is specefiek voor qualcom hardware. Deze driver wordt als build-in geladen in de kernel. Om met deze driver te communiceren zou er gebruik gemaakt moeten worden van [ioctl()](https://man7.org/linux/man-pages/man2/ioctl.2.html) om in user space de driver aan te sturen. 

## Eigen gebruik van SD interface

Omdat deze driver gebruik maakt van de propreirtery HAL laag (zie Call Chain) kan er niet direct mee gecommuniceerd worden zonder door de proprietery driver te gaan. Hierdoor is het niet mogelijk direct gebruik te maken van de pinnen/interface op de SD kaart poort.

# I2C interface

De I2C staat beschreven in de device tree include file lagoon-qupv3.dtsi. Deze wordt geinclude vanaf lagoon.dtsi. Voor de apparaten op de I2C bus wordt een mix van HAL drivers / Linux kernel drivers gebruikt. Echter kan de I2C bus direct worden uitgelezen vanuit de userspace. Dit kan gedaan worden op twee manieren. Via de command line en via de c header file <linux/i2c-dev.h>. 


***
## 

> [!WARNING]
>    - Waarschuwing gebruik i2c-tools  
> Het gebruik van deze commandos stuurt data over de i2c bus. Dit kan gevolgen hebben voor de apparaten die zich hierop bevinden. Er is een kans op data verlies of schade aan het apparaat. 

***



## I2C via command line 

De command line tools voor i2c zijn beschikbaar via de package i2c-tools (`sudo apt-get install i2c-tools`). In deze package zijn meerde tools beshcikbaar [(package manual)](https://manpages.debian.org/testing/i2c-tools/index.html):

* [decode-dimms(1)](https://manpages.debian.org/testing/i2c-tools/decode-dimms.1.en.html)
* [decode-vaio(1)](https://manpages.debian.org/testing/i2c-tools/decode-vaio.1.en.html)
* [i2c-stub-from-dump(8)](https://manpages.debian.org/testing/i2c-tools/i2c-stub-from-dump.8.en.html)
* [i2cdetect(8)](https://manpages.debian.org/testing/i2c-tools/i2cdetect.8.en.html)
* [i2cdump(8)](https://manpages.debian.org/testing/i2c-tools/i2cdump.8.en.html)
* [i2cget(8)](https://manpages.debian.org/testing/i2c-tools/i2cget.8.en.html)
* [i2cset(8)](https://manpages.debian.org/testing/i2c-tools/i2cset.8.en.html)
* [i2ctransfer(8)](https://manpages.debian.org/testing/i2c-tools/i2ctransfer.8.en.html)
* [libi2c(3)](https://manpages.debian.org/testing/i2c-tools/libi2c.3.en.html)

### ADB

Deze deel van deze commandos zijn beschikbaar in de recovery mode. In deze mode kan getest worden met de devices op de bus. 
Beshcikbaar:
* i2cdetect
* i2cdump
* i2cget
* i2cset

```Shell
ink@sfos:~$ adb shell
FP4:/ # i2cdetect -l 
```

## Detect i2c bus & devices

Om een overzicht te krijgen van alle i2c bussen die beschikbaar zijn kan de volgende regel uitgevoerd worden.

```Shell
i2cdetect -l
```

Met de output:
```Shell
127|FP4:/ # i2cdetect -l
i2c-3   i2c             sde_dp_aux                              I2C Adapter
i2c-1   i2c             Geni-I2C                                I2C Adapter
i2c-2   i2c             Geni-I2C                                I2C Adapter
i2c-0   i2c             Geni-I2C                                I2C Adapter
```

Om vervolgens alle apparten op één bus uit te lezen kan:

```Shell
i2cdetect -y -a 2
```
Met de output : 

```Shell                          
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: -- -- -- -- -- -- -- -- UU UU -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- UU -- -- -- -- -- -- -- -- --
30: -- -- -- -- UU -- -- -- -- -- -- -- -- -- -- --
40: -- -- UU -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- UU -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
```

In het voorbeeld zijn er 6 apparaten gevonden op de i2c bus met adres 0x08, 0x09, 0x26, 0x34, 0x42, 0x5A.

Om de register van één apparaat uit te lezen kan ook i2cdump gebruikt worden:

```Shell
i2cdump -y -f 2 0x5A   
```
Met de output

```Shell                                        
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: 95 30 01 b9 41 00 00 01 00 00 00 00 00 00 00 00    ?0??A..?........
10: 00 00 00 00 01 01 01 01 01 01 1b 00 40 00 00 00    ....???????.@...
20: a4 08 00 02 00 06 00 3f 05 00 00 e0 00 20 c1 20    ??.?.?.??..?. ? 
30: 81 30 eb d4 01 1e 29 18 00 80 62 00 04 00 3f 12    ?0????)?.?b.?.??
40: 00 00 00 00 00 00 00 01 99 06 64 00 5d 12 00 00    .......???d.]?..
50: 00 00 00 00 3b 80 f7 20 f0 04 00 3e 00 68 2c 20    ....;?? ??.>.h, 
60: 00 7d a8 00 14 04 40 0c 06 6e 00 00 00 5a 00 a1    .}?.??@??n...Z.?
70: 00 00 0f f1 10 08 03 f8 53 3f 1f 7d 7f 53 02 0f    ..??????S??}?S??
80: 95 30 00 b9 41 00 00 01 00 00 00 00 00 00 00 00    ?0.?A..?........
90: 00 00 00 00 01 01 01 01 01 01 1b 00 40 00 00 00    ....???????.@...
a0: a4 08 00 02 00 06 00 3f 05 00 00 e0 00 20 c1 20    ??.?.?.??..?. ? 
b0: 81 30 eb d4 01 1e 29 18 00 80 62 00 04 00 3f 12    ?0????)?.?b.?.??
c0: 00 00 00 00 00 00 00 01 99 06 64 00 5d 12 00 00    .......???d.]?..
d0: 00 00 00 00 3b 80 f7 20 f0 04 00 3e 00 68 2c 20    ....;?? ??.>.h, 
e0: 00 7d a8 00 14 04 40 0c 06 6e 00 00 00 5a 00 a1    .}?.??@??n...Z.?
f0: 00 00 0f f1 10 08 03 f8 53 3f 1f 7d 7f 53 02 0f    ..??????S??}?S??
```

Om de één register uit te lezen kan i2cget gebruikt worden

```Shell
ink@sfos:~$ i2cget --help                                                     
Error: Unsupported option "--help"!                                           
Usage: i2cget [-f] [-y] [-a] I2CBUS CHIP-ADDRESS [DATA-ADDRESS [MODE [LENGTH]]
]                                                                   
  I2CBUS is an integer or an I2C bus name                           
  ADDRESS is an integer (0x08 - 0x77, or 0x00 - 0x7f if -a is given)
  MODE is one of:              
    b (read byte data, default)
    w (read word data)       
    c (write byte/read byte)
    s (read SMBus block data)
    i (read I2C block data)
    Append p for SMBus PEC
  LENGTH is the I2C block data length (between 1 and 32, default 32)

FP4:/ # i2cget -y -f 2 0x5A 0x00
0x95 
```

Om één register te schrijven kan i2cset gebruikt worden:

```Shell
127|FP4:/ # i2cset --help                                                      
usage: i2cset [-fy] BUS CHIP ADDR VALUE... MODE                                
                                                                               
Write an i2c register. MODE is b for byte, w for 16-bit word, i for I2C block.
                                                                               
-f      Force access to busy devices
-y      Answer "yes" to confirmation prompts (for script use)

FP4:/ # i2cset -y -f 2 0x5A 0x00 0xaa b
```
> [!WARNING]
>    - Waarschuwing gebruik i2c-tools  
> Het gebruik van deze commandos stuurt data over de i2c bus. Dit kan gevolgen hebben voor de apparaten die zich hierop bevinden. Er is een kans op data verlies of schade aan het apparaat. 
>
> - Het scannen van i2c bus i2c-3 `sde_dp_aux` zorgt voor een volledig crash van het systeem en een hard reboot

# Beschikbare I2C bussen

De I2C bussen die beschikbaar zijn op de fairphone 4 kunnen achterhaald worden met i2cdetect.

```Shell
127|FP4:/ # i2cdetect -l
i2c-3   i2c             sde_dp_aux                              I2C Adapter
i2c-1   i2c             Geni-I2C                                I2C Adapter
i2c-2   i2c             Geni-I2C                                I2C Adapter
i2c-0   i2c             Geni-I2C                                I2C Adapter
```

Naast het i2cdetect commandos kan de bus ook achterhaald worden aan de hand van de linux device tree. In het lagoon.dtsi & lagoon-fp4.dtsi bestand staan de volgende i2c bussen beschreven [[Patch list for FP4 kernel support]](https://www.spinics.net/lists/linux-arm-msm/msg97351.html).

```
~/hadk/kernel/fairphone/sm7225/arch/arm64/boot/dts/vendor/qcom/lagoon.dtsi
~/hadk/kernel/fairphone/sm7225/arch/arm64/boot/dts/vendor/qcom/lagoon-fp4.dtsi
```

In de output bestanden voor de gecompilde FP4 kernel is ook één bestand beschikbaar maar daarin de volledige samengestelde overlays. Deze heeft alle includes samengevoegd tot één bestand. Dit is terug te vinden in `lagoon-mtp-overlay_fp4.dtbo.dts.tmp` in `~/hadk/out/target/product/FP4/obj/DTB_OBJ/arch/arm64/boot/dts/vendor/qcom`

```
/*aw881xx I2c is used gpio0 &gpio1 same as nfc in lagoon-pinctrl.dtsi */
&qupv3_se0_i2c {
	...
};

&qupv3_se8_i2c {
        ...
};

&qupv3_se10_i2c {
	...
};

```

In dit bestand wordt ook aangegeven welke apparaten zich op de bus bevinden:

* &qupv3_se0_i2c
  - stmvl53l3@29
    - compatible = "st,stmvl53l1";
    - reg = <0x29>;
  - st21nfc@28 {
    - compatible = "st,st21nfc";
    - reg = <0x08>;
  - aw882xx_smartpa@34
    - compatible = "awinic,aw882xx_smartpa";
    - reg = <0x34>;
  - aw882xx_smartpa@35 {
    - compatible = "awinic,aw882xx_smartpa";
    - reg = <0x35>;

* &qupv3_se8_i2c
  - synaptics_tcm@20 {
    - compatible = "synaptics,tcm-i2c";
    - reg = <0x20>;
  - himax_ts@48 {
    - compatible = "himax,hxcommon";
    - reg = <0x48>

* &qupv3_se10_i2c
  - smb1396: qcom,smb1396@34 {
    - compatible = "qcom,i2c-pmic";
    - reg = <0x34>;
  - pixelworks@26
    - compatible = "pixelworks,iris";
    - reg = <0x26>;

Als we deze lijst vergelijken met een scan van i2c bus 0-2 kunnen we de fysieke apparaten linken aan de software bus.

```Shell
FP4:/ # i2cdetect -y -a 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: -- -- -- -- -- -- -- -- UU -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- UU -- -- -- -- -- --
30: -- -- -- -- UU UU -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
FP4:/ # i2cdetect -y -a 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- UU -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- 71 -- -- -- -- -- -- -- -- -- -- -- -- -- --
FP4:/ # i2cdetect -y -a 2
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

Hieruit kunnen we concluderen dat bus 

* i2c-0 = &qupv3_se0_i2c
* i2c-1 = &qupv3_se8_i2c
* i2c-2 = &qupv3_se10_i2c

Ook valt er te zien dat we één apparaat (synaptics_tcm@20) niet terug kunnen vinden op bus i2c-1. En dat er op bus i2c-2 meer apparaten zijn die niet in het overlay bestand beschreven worden. 

# Hardware aansluiting I2C voor e-ink interface

Er is maar één connector die bereikbaar is waarop een i2c bus bevindt. De J4501 connector. Hierop bevinden zich twee "i2c" bussen. Eén van de bussen is een i3c bus, dit protocol is volledig backwards compatibility met i2c. Volgens het elektrisch schema van de FP4, [FP4 schema](https://www.fairphone.com/wp-content/uploads/2022/09/FP4_Information-for-repairers-and-recyclers.pdf) zijn dit NFC_I2C en SNS_I3C. 

![image](https://github.com/SailfishOS-for-the-fairphone-4/getting_started/assets/4376281/43ff781b-e2f7-48ca-9912-6b1a617fdb6e)

Volgens het schema bevinden de volgende apparaten zich op NFC_I2C en SNS_I3C
@ 0x?? is de notitie van het address op het schema, deze bevindt zich niet bij elk apparaat, wat tussen () staat is enige andere notitie bij het onderdeel.

* NFC_I2C
  - ST21NFCDDBGARA9 @ 0x08
  - PX8618 @ 0x22 (IRIS6)
  - AW88264A (TOP RCV &SPEAKER SMART PA)
  - AW88264A (BOT SPEAKER SMART PA)
* SNS_I3C
  - AK09918 @ 0x0C (COMPASS)

# Conclusie / Keuze

Door de overlap te bekijken tussen wat we terugvinden op het elektrisch schema en wat beschikbaar is in de software kunnen we vaststellen dat NFC_I2C bus i2c-0 is. Dit is de enige bus waarvan we weten welke dit in de software is en waar deze zich op de hardware bevindt. Ook is het mogelijk deze connector te gebruiken vanwege de plaatsing. Daarom kan voor de interface van i2c naar e-ink een interposer geplaats worden in connector J4501 om de i2c-0/NFC_I2C bus te gebruiken.
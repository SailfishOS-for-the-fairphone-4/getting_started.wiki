***
## 

> [!WARNING]
>    - Waarschuwing gebruik i2c-tools  
> Het gebruik van deze commandos stuurt data over de i2c bus. Dit kan gevolgen hebben voor de apparaten die zich hierop bevinden. Er is een kans op data verlies of schade aan het apparaat. 

***

# Beschikbare I2C bussen

De I2C bussen die beschikbaar zijn op de fairphone 4 kunnen achterhaald worden met i2cdetect.

```Shell
127|FP4:/ # i2cdetect -l
i2c-3   i2c             sde_dp_aux                              I2C Adapter
i2c-1   i2c             Geni-I2C                                I2C Adapter
i2c-2   i2c             Geni-I2C                                I2C Adapter
i2c-0   i2c             Geni-I2C                                I2C Adapter
```

Naast het i2cdetect commandos kan de bus ook achterhaald worden aan de hand van de linux device tree. In het lagoon.dtsi & lagoon-fp4.dtsi bestand staan de volgende i2c bussen beschreven. 

```
&qupv3_se8_i2c {
        ...
};

/*aw881xx I2c is used gpio0 &gpio1 same as nfc in lagoon-pinctrl.dtsi */
&qupv3_se0_i2c {
	...
};

&qupv3_se10_i2c {
	...
};


```

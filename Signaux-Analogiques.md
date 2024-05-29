# Le convertisseur analogique-numérique
Jusqu'à présent, nous traitions uniquement les signaux numériques en mode sortie (LED) et en mode entrée (bouton poussoir). Toutefois, les capteurs produisent souvent des niveaux de signaux analogiques. Un thermistor, par exemple, renvoie un niveau de tension qui correspond à la température. Comment pouvons-nous traiter de tels signaux ?

Notre potentiomètre coulissant produit un niveau de signal similaire aux capteurs analogiques et nous le connecterons à un convertisseur analogique-numérique (ADC, **A**nalog to **D**igital **C**onverter). La puce ESP32 fournit déjà un ADC 12 bits. Avec 12 bits 4096 niveaux différents peuvent être représentés, et on obtient donc une résolution de notre mesure de 1/4096 ce qui correspond à ~0.025 %

![slider](images/slider.png)

Le potentiomètre comporte 3 broches : OTA (ou OTB), VCC, GND qui doivent être connectées à la triple base de la manière suivante :| 

Potentiomètre	| Triple Base |
|:-------------:|:-----------:|
| OTA |	A0 (ADC) GPIO 36 
| VCC |	3V3 |
| GND |	GND |

Utilisez les fils Dupont mâle/femelle pour réaliser les connexions.

![slider connections](images/slider_conn.png)

Vous trouverez à nouveau une description du pilote MicroPython dans le [doc MicroPython](https://docs.micropython.org/en/latest/esp32/quickref.html#adc-analog-to-digital-conversion). L'ADC fonctionne pour une plage de 0 à 1 V uniquement, tandis que le potentiomètre produit des niveaux de signal de 0 à 3,3 V. Un atténuateur de signal permet d'adapter les gammes. Il doit être réglé sur ADC.ATTN_11DB pour notre potentiomètre 0..3.3V.


    from machine import ADC,Pin
    from time import sleep_ms

    slider = ADC(Pin(36, atten=ADC.ATTN_11DB)  # utilisez l'ADC sur GPIO 36 et réglez l'atténuateur sur 11 dB
    while True:
        print("Raw 12 bit value from slider: ",slider.read())
        sleep_ms(100)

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

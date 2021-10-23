# Hilfstabelle PIN Belegung und I2C Adressen

Diese Tabellen zeigen für diverse Wemos D1 mini- Shields die Standardbelegung der PINs sowie verwendete I2C-Adressen im Werkszustand.  
Shields ohne Versionsnummer sind Wemos-kompatible Drittanbieter-Shields, die jedoch keine Möglichkeit bieten, den Input/Output-PIN umzulöten.

Am besten lässt sich dies anhand eines Beispiels erklären:  
![shields_back][shields_back]
* Linkes Shield: PIN durch Verbinden zweier Kontaktflächen veränderbar (Auf D6 gelötet. Standard-PIN: D3, was sichtbar an dem kleinen weißen Punkt ist)  
* Rechtes Shield: PIN nicht ohne weiteres veränderbar (Standard-PIN: D4)  

***
# Pin-Belegung
<table>
<thead>
  <tr>
    <th colspan="2" rowspan="2">Shield Kompatibilitätsliste</th>
    <th colspan="8">PIN (GPIO)</th>
  </tr>
  <tr>
    <th>D1 (GPIO5)</th>
    <th>D2 (GPIO4)</th>
    <th>D3 (GPIO0)</th>
    <th>D4 (GPIO2)</th>
    <th>D5 (GPIO14)</th>
    <th>D6 (GPIO12)</th>
    <th>D7 (GPIO13)</th>
    <th>D8 (GPIO15)</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="12">Shields <br>(Versionsnummer)</td>
    <td>1-Button (v2.1.0)</td>
    <td></td>
    <td></td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Ambient Light (v.1.0.0)</td>
    <td>SCL</td>
    <td>SDA</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Buzzer (v.1.0.0)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>DHT HW-362</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>IR Controller (v.1.0.0)</td>
    <td></td>
    <td></td>
    <td>X (Send)</td>
    <td>X (Receive)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Matrix LED (v1.0.0)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>CLK</td>
    <td></td>
    <td>DIN</td>
    <td></td>
  </tr>
  <tr>
    <td>OLED 0.66 HW-699</td>
    <td>SCL</td>
    <td>SDA</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>PIR (v.1.0.0)</td>
    <td></td>
    <td></td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>RGB LED (v1.0.0)</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>SHT30 (v.2.1.0)</td>
    <td>SCL</td>
    <td>SDA</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Motor HW-648</td>
    <td>SCL</td>
    <td>SDA</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>WS2812B RGB HW-705</td>
    <td></td>
    <td>X</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>  

Wenn mehrere Shields zusammen mit einem Mikrocontroller verwendet werden sollen, muss darauf geachtet werden, dass die Shields nicht die selben PINs verwenden.  
Ausnahme sind hierbei die Shields, die SCL auf D1 sowie SDA auf D2, verwenden. Siehe hierfür die [I2C Shields-Tabelle][i2c_shields].

So darf zum Beispiel das PIR-Shield nicht gleichzeitig mit dem 1-Button-Shield verwendet werden.  

Jedoch bieten in diesem Fall beide Module die Möglichkeit, den verwendeten PIN durch Löten zu verändern:  
Hierfür muss die kleine Leiterbahn zum Standard-PIN mit einem scharfen Messer durchtrennt werden und eine Verbindung von der gewünschten PIN-Kontaktfläche zum mittleren Kontaktfeld hergestellt werden. (Siehe 1. Bild, linkes Shield. Die Verbindung zum Pin D3 wurde "laienhaft" durchtrennt.)

Besondere Beachtung ist noch dem Modul WS2812B RGB HW-705 zu schenken:  
Dieses darf nicht mit einem Shield benutzt werden, welches sich über SCL/SDA ansteuern lässt.

**Die Verwendung des PINs D4 (GPIO2) wird im Zusammenhang mit dem Projekt IoT4School nicht empfohlen, da dieser PIN von der integrierten LED des Mikrocontrollers verwendet und als Status-LED aktiv gesteuert wird.**  
Eine Ausnahme bildet der DHT HW-362, der so programmiert wurde, dass die Nutzung des PINs ermöglicht werden kann.  
Bei Modulen, wie zum Beispiel dem RGB LED (v1.0.0), sollte daher die Standardbelegung durch Löten verändert werden.  

***
# I2C-Adressen
<table>
<thead>
  <tr>
    <th>I2C Shields</th>
    <th>Adressen (Standard, [Alternative])</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>SHT30</td>
    <td>0x45, [0x44]</td>
  </tr>
  <tr>
    <td>Ambient Light</td>
    <td>0x23, [0x5C]</td>
  </tr>
  <tr>
    <td>OLED 0.66 HW-699</td>
    <td>0x3C, [0x3D]</td>
  </tr>
  <tr>
    <td>Motor HW-648</td>
    <td>0x30, [0x2D, 0x2E, 0x2F]</td>
  </tr>
</tbody>
</table>

Der I2C-Bus basiert auf zwei Leitungen (SCL u. SDA) und unterstützt die gleichzeitige Ansteuerung mehrerer Geräte.  
Einzige Bedingung ist, dass sich die verwendeten Module nicht die selbe Adresse teilen.  
Möchte man zum Beispiel zwei SHT30-Sensoren zusammenstecken, so muss vorher die Adresse eines der beiden Shields angepasst werden.  
Dies wird, analog zum Verändern des PINs, auch mithilfe des Zusammenlötens zweier Kontaktflächen erreicht.  
Meistens steht neben diesen Kontaktflächen "AD", "ADR" oder der Hexadezimal-Wert der Adressen, die dem Shield zugewiesen werden können:  
<img src="https://user-images.githubusercontent.com/85675092/137415179-577ca727-897d-46bc-b21a-c078eefcf1f2.jpg" width="200">  

[table_pin]: https://user-images.githubusercontent.com/85675092/138542825-6c903a55-5171-493a-a188-c61dfab7ce00.png
[shields_back]: https://user-images.githubusercontent.com/85675092/137412215-634f84ad-d401-4d9d-a3ce-c44ea474c5a6.jpg
[i2c_shields]: https://github.com/esdkrwl/IoT4School/wiki/Hilfstabelle-PIN-Belegung-und-I2C-Adressen/_edit#i2c-adressen
[i2c_addr_pins]: https://user-images.githubusercontent.com/85675092/137415179-577ca727-897d-46bc-b21a-c078eefcf1f2.jpg
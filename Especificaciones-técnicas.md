# Modulos

## Sensores
### Sensor PH-4502C- Temperatura y PH
Sensor de PH. Permite medir el nivel de acidez o alcalinidad de una dilución entregando una señal analógica.
Es capaz de medir el nivel de PH entre 0 y 14, con una precisión de 0.1. Se debe realizar una calibración previo a su uso.
![](https://github.com/Arlinropin/Autoponos/blob/master/sensor.PNG)

1. PH Probe Sensor Pinout
2. TO – Temperature output
3. DO – 3.3V Output (from ph limit pot)
4. PO – PH analog output 
5. Gnd – Gnd for PH probe 
6. Gnd  – Gnd for board 
7. VCC – 5V DC


Especificaciones:
* Voltaje: 5V
* Corriente de trabajo: 5-10mA
* Rango de medición de PH: 0-14
* Rango de temperatura de detección: 0-80 °C
* Tiempo de respuesta: ≤5s
* Tiempo de sedimentación: ≤60S
* Temperatura de trabajo: -10 ~ 50 ° (nominal 20 °)
* Humedad: 95% HR (nominal 65% HR)
* Dimensiones: 42×32×20 (mm)
* Señal de salida: analógica
* Potenciómetro para ajuste de ganancia
* Agujeros de montaje de la placa M3 (4 agujeros)

La salida del electrodo de pH es Millivolts, y el valor de pH de la relación se muestra de la siguiente manera (25 ℃):
![](https://github.com/Arlinropin/Autoponos/blob/master/Ph-mv.jpg)

El circuito del sensor es:
![](https://github.com/Arlinropin/Autoponos/blob/master/ph-meter.png)

### Sensor de Nivel de tanque y conductividad eléctrica

El sistema de medida que se utilizará será el amperimétirco; el cual, aplica una diferencia potencial conocida (V) a dos electrodos con una distancia conocida y mide la corriente que pasa a través de ellos.
Como se muestra en la imágen se tendrá dos lineas paralelas microstrip como electrodos para tener la distancia entre ellos fija. 
Este método se usará tambien para verificar que el nivel del agua es el óptimo para el funcionamietno del sitema. Por lo que si tenemos una medida coherente de la conductividad, eso para el sistema será un si para enví de confirmación a la app.

![](https://github.com/Arlinropin/Autoponos/blob/master/electrodo.png)

### Sensor de nivel de nutrientes (Sensor capacitivo)

Los sensores por capacitancia pueden manejar medición de nivel puntual o continua. Usan una sonda para monitorear los cambios de nivel de líquido en el tanque, acondicionando electrónicamente la salida a valores capacitivos y resistivos, que se convierten en señales analógicas. Se ponen dos placas como un capacitor, y el líquido equivaldrá al medio dieléctrico. Debido a que la señal emana solo de cambios de nivel, la acumulación de material en la sonda no tiene efecto. Los recipientes de fluido no conductor pueden indicar sondas dobles o una banda conductora externa. El uso de acero inoxidable como material de la sonda ofrece la sensibilidad adicional que se necesita para medir líquidos que son de propiedades dieléctricas bajas (constante dieléctrica menor de 4). 

![](https://github.com/Arlinropin/Autoponos/blob/master/cap.jpeg)

## Actuadores
### Bomba de agua-xilong xl-3310
Bomba sumergible compacta y robusta fabricada con material de calidad.

Especificaciones: 
- Consumo eléctrico muy reducido.
- Medidas: 7,7x4,5x5,9cm de altura
- Completamente sumergible.
- Regulador de caudal para bajar y subir el volumen de agua.
- Para agua dulce o salada.
- Altura Max: 1m.
- 5 watts de consumo.
### Iluminación

Se utilizaran LED's de colores rojo y azul para optimizar el cultivo de las plantas, dando un color vivo decorativo al sistema.

![](https://github.com/Arlinropin/Autoponos/blob/master/led_1.jpg)



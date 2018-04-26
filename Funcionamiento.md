# **_Universidad Nacional de Colombia_**
## **_Facultad de Ingeniería_**
### **_Sistemas embebidos_**

***
# Sistema de Monitoréo y Automatización a cultivos hidropónicos(NFT). 
![Sistema de Monitoréo y Automatización a cultivos hidropónicos(NFT).](https://github.com/Arlinropin/Autoponos/blob/master/logo.png)

## Integrantes
1. Arlin lisette Ropero Infante (alroperoi@unal.edu.co)
2. Fabio Segura Cano  (segurac@unal.edu.co)
3. Julián Murcia Narváez  (jamurcian@unal.edu.co)

## Resumen
Las huertas en casa se han convertido en una solución sostenible y sana para producir alimentos, libres de plagas y químicos. Ademas de agregar un ambiente natural al lugar. Sin embargo, estos cultivos requieren de cuidados, que por la rutina del día a día podríamos pasar en alto. Por eso queremos crear un sistema que le permitirá visualizar el estado de su cultivo hidropónico desde una aplicación móvil, ademas de realizar cambios en la iluminación y suministro de nutrientes para las plantas.

## Características

1. Indicará el valor relativo de PH, conductividad eléctrica, temperatura, nivel de nutrientes y estado del nivel de agua mediante una app en un dispositivo android. 
2. Realizará la inyección de nutrientes necesaria para las plantas.
3. Cuenta con un sistema de iluminación que permíte la sostenibilidad del biosistema haciendo que mejore la estética del sistema.

![](https://github.com/Arlinropin/Autoponos/blob/master/AP.png)

## Descripción funcional 

Este sistema permitirá medir conductividad eléctrica y PH en el agua, para saber si las plantas tienen la cantidad necesaria del nutriente para su crecimiento óptimo; además de informar la cantidad de agua y nutrientes disponibles para el cambio automático de estas en el circuito. También cuenta con un sistema de iluminación que compensará la falta de luz y proporcionara al montaje un plus decorativo para el hogar. 

![](https://github.com/Arlinropin/Autoponos/blob/master/funcionamiento.png)

### Módulo comunicaciones
Se tiene un servidor en el que se guardaran los datos del estado del sistema hidropónico, para que la app pueda consultarlos y mostrarselos al usuario.
![](https://github.com/Arlinropin/Autoponos/blob/master/Comunicaciones.png)

### Módulo PH, Temperatura, Conductividad eléctrica, Nivel tanque, Nivel de nutrientes y control
Se sensará el estado del agua en el tanque y nutrientes para el control de la alimentación de las plantas.
![](https://github.com/Arlinropin/Autoponos/blob/master/Tanque.png)
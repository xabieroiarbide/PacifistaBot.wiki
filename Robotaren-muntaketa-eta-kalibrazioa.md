# PacifistaBot-aren muntaketa eta kalibrazioa

## 1.Pausua: 3D-ko piezak inprimatu.

Github-ean STL fitxeroak inprimatzen hasi.

<p align="center">
  <img width="460" height="300" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/1610709638869.jpg">
</p>

## 2.Pausua: Muntaia
Atal honetan 2 zatitan bananduta daude, alde batetik muntai mekanikoa eta bestetik muntai elektronikoa. Bideo onetan [OPRobots](https://github.com/OPRobots) sortutakoa da.
[![Botón de video de montaje](https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/pacifista_tutorial_preview_img.jpg)](https://drive.google.com/file/d/10EezfLya-EukxTjCjV9P1Jr0ghWxqBgg/view)


Dena muntatzerakoan,servoak konektatu gabe, zihurtatu artikulazio guztiak ondo mugitzen diren ala ez, bestela, desmontatu eta berriro muntatu edo berriz pieza inprimitu egingo da.

 <p align="center"> Besoa luzatuta                                                      


<p align="center">
  <img width="360" height="200" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/1611818640201.jpg">
</p>

<p align="center"> Besoa jasota

<p align="center">
  <img width="360" height="200" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/1611818640196.jpg">
</p>
 

## 3.Pausua: Robotaren eskema elektrikoa eta bloke diagrama

Hona hemen, robotaren [Bloke diagrama](https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/Bloke%20diagrama.PNG) eta [eskema elektrikoa](https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/eskema.PNG).
<p align="center">
  <img width="360" height="200" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/eskema.PNG">
</p>

<p align="center">
  <img width="360" height="200" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/Bloke%20diagrama.PNG">
</p>


## 4.Pausua: Kalibrazioa

Muntaia eta artikulazioak ondo daudenean, Bluetooth modulua configuratu beharko da, eta [Servoen kalibrazio program-arekin](https://github.com/xabieroiarbide/PacifistaBot/blob/main/Arduino/Servoen%20Kalibrazioa/Servoen%20kalibrazio%20program)(GOGORATU! servoak kalibratzeko banaka kalibratu egin behar dira) guk nahi dugun artikulazio limiteak jarri ahalko dira.Bestalde, mugikorrarekin aginduak emango diogu robotari [Bluetooth Elektronics](https://www.keuwl.com/apps/bluetoothelectronics/) (Play Store-an dago ere) APP-aren bidez.

<p align="center">
  <img width="360" height="200" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/Servo1_bluetooth.jpg">
</p>

Argazki honetan ikusten dugunez,LiFe bateria PCB plakari elikatuta dagoela eta A0 pin-ean konektatuta dagoela.


<p align="center">
  <img width="360" height="200" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/Movil_app_1servo.png">
</p>

Gohiko irudian mugikorran APP-ean panel bat sortu eta kalibratzen dugu.


## 5.Pausua: Servomotoreak konektatu
Pausu honetan 12 servomotoreak plakara konektatzen dugu argazkietan bezala.
 
<p align="center">
  <img width="360" height="350" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/ServosRobot.png">
</p>

<p align="center">
  <img width="360" height="350" src="https://github.com/xabieroiarbide/PacifistaBot/blob/main/Argazkiak/PinerServosPCB.png">
</p>


## 6.Pasua: Programa nagusia 

Programa honetan 3 liburutegi izan behar ditu (Octosnake, Wire y Servo)
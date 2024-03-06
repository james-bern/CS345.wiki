![image](https://github.com/james-bern/CS345/assets/5091875/95a6058f-6c2e-4377-a5ef-fa3c63b8a88e)

# Hello
Today you will start working on your mid-semester project. 🙂👍
This homework will last 2+ weeks (next week you will also have some other stuff to do, so probably don't put this week's work off.)

# README
* ⚠️ Do not "short" (accidentally connect) the metal pads and pins on these little boards. Best bet is to either solder on header and plug into a breadboard and/or to cover the back with electrical tape.
* [Adafruit Metro Mini](https://learn.adafruit.com/adafruit-metro-mini?view=all)
* We will use an [i2c bus](https://learn.adafruit.com/working-with-i2c-devices?view=all).
* We will use [Stemma QT (qwiic)](https://learn.adafruit.com/introducing-adafruit-stemma-qt?view=all) connectors.

# Printing Stuff
* The best solution is probably to print to the little display 🙂👍
  * You can also [print to the Serial Monitor](https://www.arduino.cc/reference/en/language/functions/communication/serial/print/) using `Tools` -> `Serial Monitor`

# Spec
* **A-**
  * (Not Submitted) Before soldering anything, verify you can connect to the dev board and upload & run the Arduino Blink program.
    * You may need to select `Tools` -> `Port` -> `COM ??`.
  * (Not Submitted) ⚠️ Disconnect the dev board from USB-C before soldering!
  * (Not Submitted) Solder male header to the dev board and plug into your breadboard (make sure is "straddles the ravine").
  * (Not Submitted) Get a button working to turn on the built-in LED.
  * (Not Submitted) Get a button working to turn on an external LED.
  * (Not Submitted) Get the screen working.
    * https://www.adafruit.com/product/326
    * Note: You may need to install the library through the Arduino Library Manager (in the Arduino program NOT from a web browser)
  * (Not Submitted) Get the knob working (it also has a RGB led 🙂)
    * https://www.adafruit.com/product/4991
    * Note: Make sure to solder the big pads too!
  * (Not Submitted) Get the IR remote control & receiver working.
    * https://learn.adafruit.com/ir-sensor?view=all
    * (Optional) Look at the output of the remote when you press the buttons using the front-facing camera of a smart phone.
  * (Not Submitted) Get the big continuous rotation servo working.
    * How to [wire a servo to an Arduino](https://arduino.stackexchange.com/a/21209) with external power.
      * [More details.](https://forum.arduino.cc/t/common-ground-and-why-you-need-one/626215)
  * Draw up a design for a robotic desktop pet.
  * Prototype any sort of robotic pet.
* **A**
  * Prototype a reasonable robotic pet.
    * Don't forget what we've learned about making boxes, using screws and captive nuts, etc.
* **A+**
  * Prototype a wonderful robotic pet.
    * It should seem cute and alive. 🙂👍
![image](https://github.com/james-bern/CS345/assets/5091875/95a6058f-6c2e-4377-a5ef-fa3c63b8a88e)

# Hello
Today you will work on your mid-semester project. 🙂👍

# README
* We will use an [i2c](https://learn.adafruit.com/working-with-i2c-devices?view=all) bus.
* We will use [Stemma QT (qwiic)](https://learn.adafruit.com/introducing-adafruit-stemma-qt?view=all) connectors.
* How to [wire a servo to an Arduino](https://arduino.stackexchange.com/a/21209) with external power.
  * [More details.](https://forum.arduino.cc/t/common-ground-and-why-you-need-one/626215)

# Spec
* **A-**
  * (not submitted) Solder up the 
  * (not submitted) Verify the continuity of your switch (off vs. on) with your multimeter
  * (not submitted) 1x [LED circuit](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-led-series-resistor) on a breadboard
    * NOTE: Please include a switch
    * NOTE: You will take this apart after you get it working, but please do not skip this step.
  * 1x LED circuit on a protoboard
    * NOTE: Please include a switch
  * 2x printed out screenshots (1x top, 1x bottom) of 3D viewer of your board from the [KiCad 7.0 tutorial](https://docs.kicad.org/7.0/en/getting_started_in_kicad/getting_started_in_kicad.html)
    * NOTE: Don't forget to silkscreen your names.
* **A+**
  * 1x Add a custom outline (Edge.Cuts) to your board using a dxf you made in LAYOUT. Include mounting holes for M3 screws (NOTE: You can create the mounting holes themselves in KiCad, instead of LAYOUT, if easier.)
    * NOTE: Imagine the board is the lid of one of the little boxes we've been making 🙂👍
    * NOTE: The board outline should be no larger than 50mm x 50mm. Your hole pattern should be something reasonable, like a 45mm x 45mm square.
    * NOTE: Don't forget to use fillets!
    * NOTE: Your mounting holes should be **plated**. See here: https://forum.kicad.info/t/create-a-mounting-hole/6737/2
  * 1x Add a custom logo (Silkscreen) to your board using an image you drew in Microsoft Paint or similar (you can also use a photo, like I did of Jeannie).
  * 2x Solder wires and apply heat shrink to your own switches.
    * NOTE: Ask Jim about how to do this before you start. I need to train you on the hot air station.
* **A++**
  * 1x Model the switch in Solidworks, export as STEP, and add to KiCad so you can see it in the 3D view :)
  * (Can also be done next week; or whenever) Design a carrier board for this arduino metro mini https://www.adafruit.com/product/2590 that has an LED on it or something similar :)
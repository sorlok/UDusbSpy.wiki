Introduction
======
In order to use the code here, you'll need to hook up some hardware. 
This page describes how to do that.

## _**WARNING**_
I am not an electrical engineer; if you are also not one, then the steps listed here have a moderate chance of damaging your equipment, starting fires, causing you personal harm, etc. I take no responsibility for this guide whatsoever, and am providing it purely for informational purposes. If you don't understand electrical safety, don't do this!

(Corollary: If you have suggestions for how to make this guide better/safer/easier, please let me know!) 

## Feedback
You can contact me [on Twitter](https://twitter.com/sorlok_reaves) if you have any questions, or suggestions. I'll try my best to help!

Materials
======

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/all_items.png)

You'll need the following materials:
* 1 [Arduino Uno](https://store.arduino.cc/usa/arduino-uno-rev3) and a USB A-to-B cable (printer cable)
* 1 [Undamned USB Decoder](https://paradisearcadeshop.com/726-undamned-usb-decoder)
* 1 XBox-One controller, wired :) 
  * I used the UD/USB with the screw terminals. I am working on a separate guide for the 15-pin UD/USB that should be a little easier.
* 20 wires with male GPIO pins. ([Example](https://www.amazon.com/GenBasic-Solderless-Ribbon-Breadboard-Prototyping/dp/B01L5UJ36U/ref=pd_sbs_147_2?_encoding=UTF8&pd_rd_i=B01L5UJ36U&pd_rd_r=77V40HWRMA2FJ9V5Z5P7&pd_rd_w=bDl6I&pd_rd_wg=4WKwq&psc=1&refRID=77V40HWRMA2FJ9V5Z5P7))
* 1 SNES Extension Cable. ([Example](https://www.amazon.com/Extension-Cable-Super-Nintendo-SNES-Controller/dp/B005WMIR4C))
* Soldering Iron and Heat Shrink Tubing
  * Alternative: Electrical Tape (but solder+tubing is MUCH better)
* Multimeter or Continuity Tester
  * If you don't have this, you can use the Arduino's GPIO pins to test continuity, but that's outside the scope of this article.
* Wire strippers
* Something to mount this on when you're done (see last section for ideas)


Procedure
======
## Extension Cable Prep

* Ensuring the SNES is powered OFF, plug the extension cable into the SNES
* Cut the other end of the cable, removing the connector
* Unplug the cable from the SNES
* Strip about 15 cm of the controller cable 
  * Be **very** careful not to nick the smaller wires inside the cable
* Strip about 2 cm from each of the five (or seven) smaller wires
  * Be **very** careful not to cut any of the copper fibers
* Twist each bundle of copper fibers on each of the stripped smaller wires
* Use a multimeter or continuity tester to test each pin on the controller, and write down the color of the wire that pin is connected to. You'll need to note "5V", "Ground", "Latch", "Clock", and "Data", according to the diagram below. Do not trust the color of the wires in the diagram below; your extension cable may use differently-colored wires

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/controller_wires.png)

## Notes If You're Not Soldering

I strongly recommend soldering and heat shrink tubing any time you have two wires that need connecting. If you are going to solder, you can skip this section.

That said, if you are desperate and don't have access to a soldering iron, you can try the following:
* Line up the two wires you are connecting as shown below (we do it this way to reduce tension on the wires if thy're tugged)
* Twist the two copper wires together, and keep twisting them very tightly
* Tape over the twisted copper with electrical tape, as tightly as you can
* Keep spiraling the tape down the wire about 2 cm more

The tightly twisted copper should have good conductivity, protected by the electrical tape. Nowhere near as durable as solder, but I've used this successfully in a pinch.

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/twist_wires.png)


## Extension Cable Soldering

* Find three wires from your GPIO pin set whose colors best match the colors of the "Latch", "Clock", and "Data" wires in the extension cable.
* Cut off one of the connectors on each wire, and strip 2cm from that end (twisting the fibers into a bundle)
* Run some heat-shrink tubing onto the GPIO wires (or controller wires), as far down the wire as it will go. We are storing this here, since we won't be able to put it on the wire after we solder them together. You should put at least 1 small tube on each single wire, and possibly some larger tubing on the bundle of 3 wires together.
* Twist each pair of wires together as shown below, and then apply the solder. (There are lots of good online tutorials for this.) Be careful not to get the soldering iron anywhere near the heat-shrink tubing.
* Once the solder cools, inspect each joint and ensure its quality. Make sure there are no jagged wires or solder pieces that might pierce the heat shrink tubing and induce a short.
* Wiggle the heat shrink tubing over the solder joint and use a heat gun (or hair dryer in a pinch) to shrink it. Repeat as needed with the larger tubing. The final wire should look pretty sturdy, as shown in the image below.

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/solder_setup.png)

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/solder_wires.png)

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/shrink_tubes.png)

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/shrink_tubes_2.png)

## Undamned Screw Terminals

* Take twelve wires from your GPIO set (color doesn't matter) and cut the GPIO pin off of one end.
* Strip 0.5 cm and twist the copper strands of each wire into a bundle
* Loosen the screws on the following terminals on the UD-USB Decoder: STR,SEL,RGT,LFT,DWN,UP,P1,P2,P3,P4,K1,K2
* Stick a single wire (twisted copper side) into each of the terminals you unscrewed, and then re-screw the terminals. 
  * There should be no visible copper after this; if the wire is too long, cut it and try again. 
  * The screws will have to be very tight to hold the wires. If you know of a better way to do this, please let me know.)
* Find the "5V" wire from the SNES extension cable, strip 0.5 cm (and twist), then connect that to the "+5V" screw terminal on the UD-USB. Connect the "Ground" wire from the SNES extension cable to the "GND" screw terminal on the UD-USB.
  * In order to avoid damaging your expensive components/SNES, it is **extremely** important that these two wires are connected to the correct terminals.

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/ud_wires.png)

## Arduino GPIO Pins
* Plug the UD-USB Decoder's GPIO pins into the following Arduino slots:
  * STR = Digital 5
  * SEL = Digital 6
  * RGT = Digital 7
  * LFT = Digital 11
  * DWN = Digital 12
  * UP = Digital 13
  * P1 = Analog 0
  * P2 = Analog 1
  * P3 = Analog 2
  * P4 = Analog 3
  * K1 = Analog 4
  * K2 = Analog 5
* Plug the SNES extension cables' GPIO pins into the following Arduino slots:
  * Clock = Digital 2
  * Latch = Digital 3
  * Data = Digital 4

Including all the other pieces, the final system should look like this:

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/all_wires.png)


## Arduino Firmware

* Download [UDusbSpy.ino](https://github.com/sorlok/UDusbSpy/raw/master/UDusbSpy.ino) and copy it into the Arduino IDE. 
* Plug the USB cable into the Arduino, and plug the other end into your computer
* Click the "Upload" button in the Arduino IDE.
  * You may need to [install the USB drivers](https://stackoverflow.com/a/16173436) or [forcibly assign it to COM port 1](https://plugable.com/2011/07/04/how-to-change-the-com-port-for-a-usb-serial-adapter-on-windows-7).
* Wait for the upload process to be complete.

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/ard_ide.png)


## UD-USB and SNES

* Plug the extension cable into your SNES controller port, and plug in a game pack you don't care about (just in case :)
* Turn on the SNES. 
* Plug the XBox One controller into the UD-USB Decoder. A green LED on the UD-USB should light up
  * You might have to update the firmware of your UD-USB if a different colored light turns on:
    * Turn off the SNES, and unplug the Arduino.
    * Unplug the XBox One controller, and plug a USB A-to-A cable ([Example](https://www.amazon.com/StarTech-com-Beige-USB-2-0-Cable/dp/B0002MKBI2)) into the UD USB at one end, and your PC at the other end. 
    * Strip another GPIO wire, and screw it into the "TST" signal. Pin the other end into the "GND" terminal near digital pin 15 on the Arduino
    * Plug in the Arduino's USB cable and turn on the SNES. The UD-USB's LED should alternate flashing red and green.
    * Download the [Undamned USB Decoder firmware](http://udgametech.blogspot.com/p/firmware.html), and run UD_HIDBootLoader.exe (you might have to rename UD_HIDBootLoader.txt to UD_HIDBootLoader.exe). 
    * You should be able to use the Loader to flash the firmware now; make sure it's done before powering off the UD-USB decoder.
* See if you can control the SNES game with your XBox One controller


## Nintendo Spy
* Open NintendoSpy.exe, select "Super Nintendo" and "COM1", then start. 
* You should be able to see your button presses on NintendoSpy as you press the XBox One controller.
  * If the NintendoSpy viewer does not respond snappily to button presses, you might have a sampling issue.
    * You can try a more up-to-date version of Nintendo Spy (anything after 1.10.1 should work). I've created a [sample build here](https://github.com/sorlok/NintendoSpy/releases/tag/m1.10.1).
    * If it's still not working, I have an [experimental build](https://github.com/sorlok/NintendoSpy/releases/tag/v1.10.1) of Nintendo Spy that uses threaded callbacks and also tries to limit pressure on the main GUI thread.
* Now, fire up your stream and play for a few hours. Make sure nothing explodes!
  * Maybe don't leave this plugged in all the time?

Making It Permanent
======
If you're going to use this for long-term gaming, I'd highly recommend mounting it somehow. The two most important things to consider are:
* Immobilizing the UD-USB and Arduino boards, so that you can easily plug and unplug the USB cables without jiggling the boards.
* Immobilizing the wires connected to the screw terminals on the UD-USB. These wires are very likely to disconnect if they are not kept immobile, since the wires themselves put a lot of tension on the thin copper strands.
  * I'm working on a version of this that uses the 15-pin UD-USB (the one without screw terminals). That should solve this problem.

Note that the GPIO pins are not really a problem in general. 

In my case, I just mounted the whole setup on wood with some wood+foam sticks compressing the wires. So far it's worked great.
* If you have a 3D-printed case that works well and you'd like to share, please let me know and I'll add it to the guide!

![](https://github.com/sorlok/UDusbSpy/raw/master/tutorial_images/sample_mount.png)


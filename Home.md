UDusbSpy comprises two parts:
* **Hardware** - Uses a [UD-USB Decoder](http://forums.shoryuken.com/discussion/186701/undamneds-usb-decoders-usb-to-jamma-etc) to process XBox controller input
* **Firmware** - Runs a modification of [Nintendo Spy](https://github.com/jaburns/NintendoSpy) to allow displaying controller inputs on screen.

The intersection of the two is an [Arduino Uno](https://store.arduino.cc/usa/arduino-uno-rev3) that shifts the raw XBox controller inputs into the format that the SNES expects, simultaneously informing a computer (over COM1) what the current input state is.

Check out the [Hardware Modifications](https://github.com/sorlok/UDusbSpy/wiki/Hardware-Modifications) section if you'd like to try this out! Note this is super experimental at the moment; it works, but there may be flaws!

Demo video:
https://www.youtube.com/watch?v=WQjhXfD8nm4

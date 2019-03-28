I've been testing the battery life of the Particle boards over the past week and a half. I've been using an Adafruit 3.7V 2000 mAh battery. In this very unscientific test, I find that with my current code and an LED, no additional hardware yet, I get about two to three days of battery life on the Argon and about 6-7 days on the Xenon. This isn't bad, but I'd like the Xenon ones to last for at least a month.

To accomplish this, I'm experimenting with turning the cloud connection on the Xenon devices off when not in use. The truth is, though, that I don't think I need a cloud connection for the Xenon at all, since all the cloud communication happens through the Argon gateway. I am thinking that maybe I can turn the entire radio off and only turn it on periodically to check if the `mode` or `brightness` has updated. 

For now, the only time the Xenon actually needs a cloud connection is when I need to flash new firmware and I can also do this by [manually setting](https://docs.particle.io/tutorials/device-os/led/xenon/) the device to `OTA Firmware Update` mode. If I wanted to make this some sort of official product, I'd have to figure out a workaround, likely by sending a message first to the Argon gateway and then have that relay it to the Xenon.

# 2/27/19
Maybe make an op-amp circuit for the blink? https://www.electronics-tutorials.ws/opamp/op-amp-multivibrator.html

# 3/28/19

https://www.electronics-tutorials.ws/waveforms/generators.html
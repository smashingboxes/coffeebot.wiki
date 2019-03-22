## What is Coffeebot?
Using a [Particle Photon](https://store.particle.io/collections/photon) at the heart, coffeebot takes button presses to update an on-board LCD module with a running counter of the time since the brew was completed. At the same time, coffeebot logs the press event to Particle's backend. Particle has an integration with [IFTTT](https://ifttt.com) that allows the posted event to act as a trigger event. This trigger can be directly connected with a slack post (another IFTTT service) to provide a customized post based on the trigger.

## Particle Photon
Most of the "heavy-lifting" is done by this IoT board. Extensive documentation can be found on the [Photon Datasheet](https://docs.particle.io/datasheets/wi-fi/photon-datasheet/). At it's core, the Photon board is made up of...
- STM32F205RGY6 (an ARM Cortex M3 Microcontroller)
- Broadcom BCM43362 (a wifi chipset supporting 802.11b/g/n)
- FreeRTOS (a common open-sourced realtime OS)
Particle simplifies most of this, with a [web-based IDE](https://build.particle.io/) & OTA platform that allows most Arduino (*.ino) code to be loaded as an app while the Photon maintains connection with the network.

## LCD Display
The display module we use is made by Newhaven Display Intl. Reviewing the [datasheet](https://www.newhavendisplay.com/specs/NHD-0216K1Z-NSW-BBW-L.pdf), the display uses a common 8-bit/4-bit communication protocol that Arduino supplies a [library](https://www.arduino.cc/en/Reference/LiquidCrystal) for. Using the library, we can make calls directly from the app to print characters onto the display.
From the datasheet, the display uses ~1mA on average, which is easy for USB to supply. It is important to note that the display does need the supplied voltage to be 5V, so although the particle board can be run off of 3.3V (common voltage for chipsets), the display will not function at that voltage.

## Backend
As mentioned, a simple `Particle.publish()` call posts events to Particle's console. Particle provides a service within IFTTT to use these events as triggers. Slack also provides a service on IFTTT, so when the event is triggered, a slack post is made to the given #coffeebot channel.
The downside is that the IFTTT connection is made to a given slack account. In the future, it would be best to have the Photon make a direct post to the Slack Inbound Webhook (similar to doorbot). HTTPS is not supported on the Photon out-of-the-box, so some considerations need to be made on the best way to make the connection.

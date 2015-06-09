# NetsendPD

A multi-channel audio streaming proof of concept for portable scenarios. 

This project allows you to stream any multi (2 and more) channel audio from your Mac/PC server in realtime to your mobile iOS clients. At the same time, clients are able to communicate with server via OSC protocol.

Additionally, you can use iBeacons to mark arbitrary anticipated locations of loudspakers.

---

## Requirements:

* **iOS 7.0+** (it's possible to build it against 6.0, but not recommended)

* **Python 2.7 with modules**: [pyosc](https://trac.v2.nl/wiki/pyOSC), [pybonjour](https://code.google.com/p/pybonjour/)

* **[Pd-extended](http://puredata.info/downloads/pd-extended) v0.43.4 and up** (you might need to check if Pd can find all external objects used in test patch)

* **Mac or PC** server connected to a wireless spot via **LAN cable** and, ideally, the Wi-Fi spot should work in **5Ghz frequency.**

* (Optional) **Estimote (or any other) iBeacons** for indoor positioning 

---

## Architecture

![NetsendPD overview](http://i.imgur.com/jrxRfkm.png)

The system is made of 3 main parts:

* **iOS client**. Application that receives and outputs audio. It advertises the client via Bonjour protocol, and can send connect/disconnect messages to server.

* **Bonjour server**. This is a simple python script that works with pybonjour and monitors local network for new iOS clients. It communicates with Pd patch via OSC protocol, and connects/disconnects available clients when needed.

* **Pd patch**. This patch streams sound input either from Pd objects, audio files, or external input routed via jack or [Soundflower](http://cycling74.com/products/soundflower/).

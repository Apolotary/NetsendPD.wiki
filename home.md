# NetsendPD

A multi-channel audio streaming proof of concept for portable scenarios.

This project allows streaming any multi (2 and more) channel audio from a Mac/PC server in realtime to mobile iOS clients. At the same time, clients are able to communicate with server via OSC protocol, and automatically reconfigure themselves depending on the proximity to iBeacon indoor positioning markers.

---

## Requirements:

* **iOS 7.0+** (it's possible to build it against 6.0, but not recommended)

* **Python 2.7 with modules**: [pyosc](https://trac.v2.nl/wiki/pyOSC), [pybonjour](https://code.google.com/p/pybonjour/)

* **[Pd-extended](http://puredata.info/downloads/pd-extended) v0.43.4 and up** (you might need to check if Pd can find all external objects used in test patch)

* **Mac or PC** server connected to a wireless spot via **LAN cable** and, ideally, the Wi-Fi spot should work in **5Ghz frequency.**

* (Optional) **Estimote (or any other) iBeacons** for indoor positioning

---

### Setup

1. Download or clone this repository to your local folder. Open up and try to build an iOS project.

2. If you're using an updated version of **libpd** and you have no sound, take a look at [this issue](http://createdigitalnoise.com/discussion/32693/ios-is-it-possible-to-implement-audio-streaming-over-local-network-with-libpd#latest)

3. Go to **Pd patch and scripts** folder and check if Pd patch has all externals up and running, and python script runs without compatibility errors. You might need to install the following modules: [pyosc](https://trac.v2.nl/wiki/pyOSC), [pybonjour](https://code.google.com/p/pybonjour/)

4. Finally, connect your **Mac/PC** server to your wireless router via **LAN cable** and turn off wireless network. If possible, switch the wireless router to **5Ghz frequency**. Ideally, this would mitigate most of the network issues. If this frequency is not available, **try at least a wired LAN connection for server**, as it would still significantly reduce network noise.

5. If you are using iBeacons (e.g. [Estimote iBeacons](http://estimote.com/)), make sure that the minor value of an iBeacon corresponds to the number of channel you want to place in the same location.
---

### Usage

1. Go to **Pd patch and scripts** folder, open up **multistream.pd** (see further about picking sound sources)
2. In **Xcode project**, build this application for every device you want to use.
3. When application starts, select a **unique channel number** (in current demo **1-6**)
4. In **Pd patch and scripts** folder, run the **bonjourBrowseOSC.py** script
5. You should hear some white noise and oscillating sound coming from your device. If you don't hear anything, check for **volume level**, and make sure that **silent mode is switched off**

---

### Picking a sound source

In **[pd audio_source]** subpatch you can find various sound sources. Simply reconnect each outlet to **[s~ stream_audio_n]** objects for each channel. **[adc~]** object is used to stream any audio received from Pd sound input device.

To route audio from elsewhere on **Mac OSX** you need to:

1. Install [Soundflower](http://cycling74.com/products/soundflower/)
2. Open **Audio MIDI setup**, pick **Soundflower 2ch or 64ch** as both default input and output
3. In Pd, go to **Media -> Audio Settings** and pick Soundflower both as input and output.
4. Run the application, script and patch. Route everything from **[adc~]** object in patch to streaming outputs
5. Play something on your computer. You should now hear the sound coming from iOS devices instead of speakers.

<!--
## Architecture

![NetsendPD overview](spatial_overview2.png)

The system is made of 4 parts:

* **iOS client**. Application that receives and outputs audio. It advertises the client via Bonjour protocol, and can send connect/disconnect messages to server.

* **Bonjour server**. This is a simple python script that works with pybonjour and monitors local network for new iOS clients. It communicates with Pd patch via OSC protocol, and connects/disconnects available clients when needed.

* **Pd patch**. This patch streams sound input either from Pd objects, audio files, or external input routed via jack or [Soundflower](http://cycling74.com/products/soundflower/).

* **iBeacons**. Additionally, you can use iBeacons to mark arbitrary anticipated locations of loudspakers. -->

---

### Testing

| Session # | Test case 1  | Test case 2  |
|-----------|--------------|--------------|
| 1         | 2.5          | 4.86         |
| 2         | 3.2          | 5.75         |
| 3         | 2.23         | 5.62         |
| 4         | 4.48         | 6.47         |
| 5         | 1.8          | 6.18         |
| 6         | 2.38         | 10.13        |
| 7         | 3.46         | 5.92         |
| 8         | 4.63         | 6.64         |
| 9         | 2.33         | 7.45         |
| 10        | 3.45         | 5.61         |
| 11        | 3.13         | 7.14         |
| 12        | 5            | 7.06         |
| 13        | 2.78         | 6.19         |
| 14        | 3.28         | 6.86         |
| 15        | 2.26         | 9.66         |
|           |              |              |
| Average   | 3.1273333333 | 6.7693333333 |

(Excerpt from the related paper submission)

To evaluate robustness of developed system, we conducted a series of tests to determine how quickly the system can rearrange channels when the virtual or physical positions of mobile devices are changed. The testing set-up consisted of two iBeacons by Estimote, with advertising interval of 100 ms and signal strength $-20$ dBm, and devices: Apple iPhone 5 and iPad mini 2. Fifteen test sessions were conducted, where only left and right channels were exchanged. In the second part of the test, the iBeacons had to be placed in approximately 150 cm distance between each other (the actual value may vary due to network conditions); otherwise the Bluetooth signal interference could slow marker detection on the client side.

In each session, the channels were at first swapped virtually through a client-side GUI, and then physically, by switching the positions of smartphones. At each step, the time between the start of session and the end of channel reconfiguration on both clients was measured. On the average, the readjustment took 3.12 s in the first case, and 6.76 s in the second. The results comprise the time spent on user input and relocation of mobile devices in the first and second cases respectively.

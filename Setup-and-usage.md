# Setup and usage

If something doesn't work, please create an issue [here](https://github.com/Apolotary/NetsendPD/issues)

---

### Setup

1. Download or clone this repository to your local folder. Open up and try to build an iOS project.

2. If you're using an updated version of **libpd** and you have no sound, take a look at [this issue](http://createdigitalnoise.com/discussion/32693/ios-is-it-possible-to-implement-audio-streaming-over-local-network-with-libpd#latest)

3. Go to **Pd patch and scripts** folder and check if Pd patch has all externals up and running, and python script runs without compatibility errors. You might need to install the following modules: [pyosc](https://trac.v2.nl/wiki/pyOSC), [pybonjour](https://code.google.com/p/pybonjour/)

4. Finally, connect your **Mac/PC** server to your wireless router via **LAN cable** and turn off wireless network. If possible, switch the wireless router to **5Ghz frequency**. Ideally, this would mitigate most of the network issues. If this frequency is not available, **try at least a wired LAN connection for server**, as it would still significantly reduce network noise.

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

To route audio from elsewhere on **Mac OSX** you need:

1. Install [Soundflower](http://cycling74.com/products/soundflower/)
2. Open **Audio MIDI setup**, pick **Soundflower 2ch or 64ch** as both default input and output
3. In Pd, go to **Media -> Audio Settings** and pick Soundflower both as input and output.
4. Run the application, script and patch. Route everything from **[adc~]** object in patch to streaming outputs
5. Play something on your Mac, you should now hear the sound coming from iOS devices instead of speakers.

More useful blog posts on audio routing: [Live-stream system audio from OSX Mountain Lion with Icecast2 and Darkice](http://dzello.com/blog/2012/11/21/live-stream-audio-from-osx-mountain-lion-with-icecast-and-darkice/), [Use Soundflower to Route Mac System Audio into Pure Data](http://blog.andrewstella.com/2012/09/use-soundflower-to-route-mac-system.html)


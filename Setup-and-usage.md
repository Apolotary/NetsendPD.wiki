# Setup and usage

If something doesn't work, please create an issue [here](https://github.com/Apolotary/NetsendPD/issues)

---

### Setup

1. Download or clone this repository to your local folder. Open up and try to build an iOS project.

2. If you're using an updated version of **libpd** and you have no sound, take a look at [this issue](http://createdigitalnoise.com/discussion/32693/ios-is-it-possible-to-implement-audio-streaming-over-local-network-with-libpd#latest)

3. Go to **Pd patch and scripts** folder and check if Pd patch has all externals up and running, and python script runs without compatibility errors. You might need to install the following modules: [pyosc](https://trac.v2.nl/wiki/pyOSC), [pybonjour](https://code.google.com/p/pybonjour/)

4. Finally, connect your mac/PC server to your wireless router via LAN cable and turn off wireless network. If possible, switch the wireless router to 5Ghz frequency. Ideally, this would mitigate most of the network issues. If this frequency is not available, try at least LAN connection for server, as it would still significantly reduce noise.

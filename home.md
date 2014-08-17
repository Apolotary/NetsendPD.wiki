# NetsendPD

A multi-channel audio streaming proof of concept for Pd+iOS architecture. 

In a nutshell, this project allows you to stream any multi (2 and more) channel audio from your mac/PC server in realtime to your mobile iOS clients. At the same time, clients are able to communicate with server via OSC protocol.

---

## Requirements:

* **iOS 7.0+** (it's possible to build it against 6.0, but not recommended)

* **Python 2.7 with modules**: [pyosc](https://trac.v2.nl/wiki/pyOSC), [pybonjour](https://code.google.com/p/pybonjour/)

* **[Pd-extended](http://puredata.info/downloads/pd-extended) v0.43.4 and up** (you might need to check if Pd can find all external objects used in test patch)

---

## Use case examples

Why would you need to stream audio to so many devices? Just a few examples:

* Your friends came over and you decide to watch a movie. It has some fancy 5.1 channel sound, and while you don't have this system at home, luckily you and your friends have the exact amount of tablets or phones. 

* You're at the party or at some small music event. On your mac/PC there's a set of virtual musical instruments, to which you want to give a simultaneous access to other musicians. Ideally, they should be able to control instruments from their phones while receiving sound output for monitoring in real time.












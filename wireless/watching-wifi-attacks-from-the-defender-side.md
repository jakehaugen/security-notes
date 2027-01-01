# Watching my own WiFi attacks from the defender side

**Lab:** a separate WiFi network on its own router, walled off from my home network  
**Category:** Wireless / monitoring and detection  
**Sensor:** Raspberry Pi 3 + TP-Link TL-WN722N in monitor mode  
**Attacker:** ESP32 Marauder V8, a phone as the target  
**Goal:** build a passive sensor out of hardware I already owned, then watch my own attacks land from the defender's seat  
**Solved:** Dec 31, 2026  

So far I had only run WiFi attacks from the attacker's side and watched the victim react. This time I wanted the other seat: a sensor that sits on the channel, hears the attack in the air, and tells me what it sees. Everything here runs against a network I built and own, on a subnet isolated from my home network. I never pointed the attacks at anyone else, and the sensor only ever listened.

The whole thing runs on a Raspberry Pi 3 I bought in 2018 and a TP-Link USB WiFi adapter that cost about fifteen dollars. No new hardware.

## The idea: monitor mode

A normal WiFi radio only hands you the traffic for the network it has joined, and only after it has joined. Monitor mode drops that filter. The radio stops being a client and just reports every 802.11 frame it hears on the channel, no matter who sent it or who it was for.

That matters for watching an attack, because the frames an attacker forges are management frames: the small control messages that handle joining and leaving a network. On WPA2 those frames are not encrypted and not authenticated. So a passive radio parked on the right channel reads a forged deauth frame exactly as the target device reads it, without ever joining anything or sending a single packet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pi-sniffer-flow-dark.svg">
  <img alt="The attacker sends forged frames over the air to my lab network. The Pi, in monitor mode on the same channel, reads every frame without joining, and feeds Kismet for live alerts and Wireshark for raw frames." src="images/pi-sniffer-flow-light.svg">
</picture>

## One honest limit up front

The Pi's built-in WiFi and the TP-Link adapter are both 2.4 GHz only. My earlier attacks ran against `lab-5`, the 5 GHz side of my lab, and neither radio here can hear 5 GHz. So I re-ran the attacks against `lab-24`, the 2.4 GHz side, and watched those. The frames are identical, they just ride a 2.4 GHz channel instead. Adding a 5 GHz adapter later is a clean bolt-on: it shows up as a second interface and I park it on the 5 GHz channel. Nothing here gets thrown away.

## Setting up the sensor

1. **Fresh Pi OS.** The Pi was old and I did not know its login, so I reflashed it rather than fight it. Raspberry Pi OS Lite 64-bit with Raspberry Pi Imager, SSH enabled, hostname set, headless over Ethernet. A reflash also guarantees a current kernel, which matters in the mistakes section below.
2. **Confirm the adapter.** `lsusb` showed the TP-Link as a Realtek RTL8188EUS. Good, that is the chip I expected.
3. **Turn on monitor mode.** `sudo airmon-ng check kill` to stop the background WiFi services, then set the adapter to monitor mode. It came up as a second interface, `wlan1`.
4. **Prove it works.** A quick `tcpdump` on channel 1 immediately printed beacon frames from `lab-24` and from a few neighbors. The sensor was hearing the air.

## Giving it a dashboard: Kismet

`tcpdump` works but it is a firehose. I wanted a dashboard with a device list and, more to the point, attack alerts. That is Kismet: it runs on the Pi, serves a web page, and has built-in detectors for common WiFi attacks.

I installed it from Kismet's official repo, pointed it at `wlan1`, and set it to serve on the whole LAN so I could open the dashboard from any device, including an always-on iPad. The first visit to `http://pi-sniffer:2501` sets an admin login.

One setup note that bit me later: by default the sensor hops across channels looking for everything. For watching one attack, I locked it to channel 1 so it never looked away from `lab-24`.

## Watching a deauth land

This was the core goal. I connected my phone to `lab-24`, then ran a Deauth Flood from the Marauder V8 against that network.

The Kismet Alerts tab fired **DEAUTHFLOOD** within seconds: class DENIAL, severity medium, naming `lab-24`'s MAC as the source and my phone's (randomized) MAC as the target. I was watching my own attack from the defender's side, which is exactly what I built this for.

![Kismet firing a DEAUTHFLOOD alert while the V8 ran a deauth against my lab network](images/deauth-alerts-masked.png)

## A second attack, a different alert

Then I ran the V8's Channel Switch attack against `lab-24`. This one forges a beacon field that tells clients to move to a new channel.

Kismet fired a different and louder alert: **CRYPTODROP**, class SPOOF, severity high. The text said `lab-24` had changed its advertised encryption from WPA2 to Open, which may indicate impersonation. That is the forged beacons giving themselves away: they did not carry the real network's security settings, so Kismet read it as the access point suddenly dropping its encryption, which is the fingerprint of someone impersonating it.

So two different own-attacks produced two clearly different detections: a deauth showed up as denial of service, and a channel switch showed up as spoofing or impersonation, one notch more severe.

A detail worth keeping: while the deauth was running, my phone showed a "wrong password" error. The password was fine. A continuous deauth blocks the join handshake from finishing, and the phone misreports that as a bad password. The phone rejoined on its own the moment I stopped. That same confusion is the lever a fake-network or captive-portal attack leans on.

## The microscope: one frame in Wireshark

Kismet tells you an attack happened. Wireshark lets you read the actual frame that triggered it. I captured a short slice of the attack on the Pi with `tcpdump`, copied the file to my Mac, and opened it with the display filter `wlan.fc.type_subtype == 0x0c`, which shows deauthentication frames only.

Four things stood out in a roughly ten second capture:

- **Volume.** Out of 22,331 frames, 8,417 were deauths, around 800 a second. That is the "flood."
- **A forged source.** The frames claimed to come from `lab-24`'s own MAC address. The V8 is an Espressif chip, not my ASUS router, so it was impersonating the access point's address.
- **A pinned sequence number.** Every single frame carried sequence number 4095, the maximum. Real access points increment that counter frame by frame. A fixed number on every frame is a clear tool fingerprint.
- **The excuse.** Expanding one frame showed the reason code: 2, "Previous authentication no longer valid." That is the pretext the frame hands the phone to make it disconnect, and the phone obeys because the frame is not authenticated.

![A single forged deauth frame in Wireshark: the reason code, the forged source, and the pinned sequence number](images/wireshark-deauth-frame-masked.png)

That reason code ties the whole thing back to the defense. The attack works only because management frames go unprotected on WPA2. Protected Management Frames, which I tested on the 5 GHz side of this lab, is what makes a device ignore a forged frame like this one.

## What this gives you

- **A cheap, honest sensor.** A spare Pi and a fifteen dollar adapter is enough to see WiFi attacks in the air, because the frames that matter are sent in the clear.
- **Two levels of detail.** Kismet for "something is happening and here is what kind," Wireshark for "here is the exact frame and why it worked."
- **Detection is not prevention.** This setup sees the attack. It does not stop it. The fix for the deauth is still PMF on the router. The sensor is how you notice, and how you tell a deauth apart from a channel switch.

## Mistakes I actually made

**I went to build a driver I did not need.** Everything I had read said this adapter needs an out-of-tree driver for monitor mode, so I started compiling one. It failed on the Pi's current kernel with a missing-header error, which turns out to be a known breakage on recent kernels with no merged fix. I was about to go chase a patched fork when I stopped and tested the driver already in the kernel. It did monitor mode fine. The first thing to try should have been the driver that ships in the box.

# What WiFi probe requests leak

**What I did:** passively listened to the probe requests devices around me broadcast, then tried to roughly locate one  
**Hardware:** ESP32 Marauder V8 (dual-band), stock antenna  
**Tools:** ESP32 Marauder (Probe Request Sniffer)  
**Goal:** see what devices give away just by looking for WiFi networks, and how far I could get identifying and locating one  

This one is not an attack. I did not send anything or join anything, I just listened. Probe sniffing is passive, so it is legal to do, but it hears every device in range, not only mine, so I have masked anything that points at a real person or place.

## What a probe request is

When a device is not connected to WiFi, it looks for networks by broadcasting probe requests. Some are generic, just asking "are there any networks out there?" Others are directed, naming a specific network the device remembers and asking if it is nearby. The named ones are the interesting part, because a device naming a network is telling anyone listening about a place it has been.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/probe-flow-dark.svg">
  <img alt="Two kinds of probe request from a device hunting for known networks. A wildcard probe just asks 'anyone there?' and gives no network name away. A directed probe names a network the device trusts and leaks that SSID in the clear. A Marauder sniffer nearby hears both, and from the directed probe it learns the network name and the device's MAC." src="images/probe-flow-light.svg">
</picture>

## Running it

On the Marauder V8 I opened the Probe Request Sniffer and let it run, then toggled WiFi off and on on one of my own devices to make it send a burst. It prints a line per probe: a source MAC, and the network name if the probe is directed.

![The V8 probe request sniffer showing MACs and the networks they are looking for](images/probe-sniffer-neighborhood.jpg)

## What I saw

Most lines were `<hidden>`, which are generic wildcard probes. That is the privacy-friendly behavior, nothing leaks. The named ones told a story:

- My own test network showed up from a device remembering it. Expected, and that device used a randomized MAC, so no harm.
- A personal-hotspot name (the default "iPhone" style) showed up from a device remembering it. Its MAC was also randomized, but the network name still leaked. So MAC randomization hides the device's identity, not the name of a network in a directed probe.
- A default ISP router name I did not recognize showed up over and over, from a Google device using a real, non-randomized MAC. That was the biggest leak: a device broadcasting both a stable, trackable identity and a network from its past, repeatedly.
- A couple of joke network names people had clearly set for fun.

The same unrecognized ISP network name turned up from a second, different device too, with a third smart-home-looking device in the mix. Several gadgets all remembering the same network points to one household nearby, the kind of place that used that ISP and has a few phones and smart-home things.

## Trying to locate it

I could not pull a clean signal-strength number for that device, and here is why: the tool's signal monitor only tracks devices that are associated with a network it has scanned. This device was only probing, not connected to anything I could see, so it never showed up there. An associated client gives you a clean reading. An unassociated prober you can only chase by moving around.

So I did it the low-tech way. The device sent its probes in bursts, a little cluster at a time with gaps between, so I used bursts caught per minute as a crude distance meter. I carried the V8 around and waited at each spot. Indoors the strongest reception was right at one window, which makes sense, because WiFi passes through glass far better than through walls, so a window is basically an RF gap in the house. Outside, the bursts came in strongest from one direction.

Both readings agreed on the same side of the house. That is as far as I took it. "A device at a neighbor on that side" is the finding. I did not try to pin the exact house or figure out whose it is. That is past what an omni antenna and sporadic probes can do cleanly, and tracking down a stranger's house is not something I want to do. Knowing where to stop is part of this.

## How you defend against it

- Keep MAC randomization on. It is the default on modern phones and laptops, and while it does not stop directed probes entirely, it breaks the trackable-identity part.
- Forget old networks you do not use. A device only probes for names it remembers, so a shorter memory leaks less.
- The devices that leak the most are older phones and smart-home gear that do not randomize and keep asking for networks by name. Worth knowing which of your devices those are.

(This is the passive side of my WiFi work, just listening. The active side, deauth and getting past Protected Management Frames, is in a [separate writeup](which-wifi-attacks-get-past-pmf.md).)

# Knocking my own devices off WiFi with a deauth

**Target:** my own home WiFi devices, an Epson printer and a Nest Connect (the bridge for my smart lock)  
**Hardware:** Flipper Zero with the official WiFi Dev Board (ESP32-S2), running ESP32 Marauder  
**Tools:** ESP32 Marauder, the macOS print queue, my router's device list  
**Goal:** see whether a deauthentication attack can knock my own devices offline, which ones it works on, and why  

I did this against my own network, my own devices, and my own gear. Sending deauth frames at a network you do not own is illegal, so I never pointed this at a neighbor, a public network, or anything that was not mine. If you want to try it, do it on your own equipment only.

## What a deauth actually is

WiFi has a set of management frames that handle joining and leaving a network. One of them is the deauthentication frame, which tells a device "you are disconnected." On most networks those frames are not authenticated, so anything on the channel can forge one and send it on behalf of the access point. A forged deauth frame is indistinguishable from a real one, so the device accepts it and drops off. It reconnects a moment later, and if you keep sending the frames, it keeps getting kicked.

## Finding my own devices first

Before attacking anything I mapped what was on my network with Marauder:

1. **Scan all** to pick up the access points and the connected devices in one pass.
2. **List** the access points, find my own network, and **Select** it.
3. **List** the stations to see the devices talking to my network. Each one shows up as a MAC address.
4. Looked up the first half of each MAC (the vendor prefix) to guess what each device was.

That gave me a short inventory on 2.4 GHz: a Google/Nest device, an Epson printer, and a couple of smart-home gadgets. The board only hears 2.4 GHz, so anything on 5 GHz, including my phone and laptop, never showed up. That gap matters later.

## The printer: clean and repeatable

The printer was the easiest target. It is 2.4 GHz only and does not roam, so it stays on one channel where the board can always reach it.

1. **Select station** on the Epson.
2. **Attack, then deauth**, and let it run.
3. A few seconds in, I sent a print job from my Mac.

The job went into the print queue and then hung. The macOS print queue showed it plainly:

![macOS print queue showing the job stuck with "The printer is unreachable at this time"](images/deauth-printer-unreachable.png)

I stopped the attack, the printer rejoined WiFi within a minute, and the queued job printed on its own. I ran it several more times and it knocked the job out every time.

## The Nest Connect: the bridge is the target, not the lock

My smart lock is a Nest x Yale, and I wanted to see if I could knock it offline. It turned out I could not attack the lock directly.

The lock is not a WiFi device. It talks to a small box called the Nest Connect over Thread, a separate low-power radio, and the Connect bridges to WiFi on 2.4 GHz. Marauder only sees WiFi, so the lock itself never appears in the station list. The Connect does.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/deauth-flow-dark.svg">
  <img alt="How the phone app reaches the lock, and where the attack cuts it. Every command goes through the bridge: the phone app over the internet to the home router, the router over 2.4 GHz WiFi to the Nest Connect, and the Connect over Thread to the smart lock, which is not on WiFi itself. A Flipper with a dev board forges deauth frames on my own 2.4 GHz network and knocks the Nest Connect offline, so app control drops. The board is 2.4 GHz only, so 5 GHz devices are out of reach, and app control comes back 15 to 30 seconds after the attack stops." src="images/deauth-flow-light.svg">
</picture>

So I targeted the Connect:

1. **Select station** on the Nest Connect (the Google/Nest device on 2.4 GHz).
2. **Attack, then deauth.**

The Connect dropped off my router's connected-devices list within a few seconds. When I tried to operate the lock from the app during the attack, the command just spun and never completed. I stopped the attack and the Connect came back in about 15 to 30 seconds. I repeated it several times and it tracked my attack on and off each time, which is what told me it was my doing and not a fluke.

What this cuts is the cloud link: remote lock and unlock from the app, and status in the app, stop working while the attack runs. The lock's physical keypad runs over Thread, not WiFi, so a WiFi deauth does not reach it. I am describing that from how the system is built, not from a keypad test. One thing worth knowing: a command sent during the attack is not lost, it can still run once the bridge reconnects, the same way a queued print job completes afterward.

## The doorbell: out of reach on 5 GHz

I also tried my Nest Hello doorbell, and this is the honest part. A couple of times the live view dropped during an attack, but most attempts did nothing, and when I checked my router the doorbell was connected on 5 GHz. The dev board only works on 2.4 GHz, so it cannot see or reach a device sitting on 5 GHz. Because of that, I cannot say the drops I saw were caused by my attack rather than the camera reconnecting on its own, so I am not claiming the doorbell as a hit. The lesson I took is to check the band before trusting a result.

## Why some targets and not others

The difference was not the attack, it was the target. A fixed, 2.4 GHz device like the printer or the Nest Connect is always in the board's range, so the attack lands every time. A device on 5 GHz, like the doorbell, is out of reach for a 2.4-only board no matter what. So the reliable targets for a board like this are the simple, fixed, 2.4 GHz devices, which is a lot of the cheap smart-home and office gear on a network.

There is a second point in the Nest Connect result: smart-home gear often sits behind a bridge, and the bridge is the WiFi attack surface, not the end device. You do not have to reach the lock to take it off the network, you reach the thing it depends on.

## What this means

A device you can deauth is a device you can cut off from its cloud. A camera stops recording and alerting, and a smart lock loses its app control and status, all while looking like a flaky connection. Deauth has been used in the real world against WiFi cameras for exactly this reason.

That these attacks worked at all told me my network was not using Protected Management Frames (PMF), the feature that makes a device ignore forged management frames. With PMF on, a deauth against a device that supports it does nothing.

## This is not new

The deauth weakness is a known flaw in the original 802.11 design, not something I found. The fix has existed for years: 802.11w, which adds Protected Management Frames and ships as part of WPA3. I was reproducing a documented problem on my own gear to see it first-hand, not discovering anything.

## How you defend against it

- **Turn on WPA3, or WPA2/WPA3 mixed mode, on your router.** That enables PMF, and forged deauth frames get ignored by the devices that support it. Older gear that only speaks WPA2 stays exposed, which is its own thing to know about your network.
- **For cameras and smart locks,** understand what breaks when the device loses WiFi. A lock that still works on its keypad is better off than a camera that simply goes blind.
- **Know that band-steering and 5 GHz exist.** They are why the same attack lands on one device and not another.

## Mistakes I actually made

I nearly wrote up the doorbell as a successful hit, because I had seen its feed drop during an attack. Then I checked the router and found it was on 5 GHz, which my 2.4-only board cannot reach, so I could not actually attribute those drops to my attack. I cut that claim. The lesson I took is to confirm a result is mine before writing it down, especially when the target is something I cannot fully see.

# Which WiFi attacks get past Protected Management Frames

**Lab:** a separate WiFi network on its own router, walled off from my home network  
**Category:** Wireless / availability (denial of service)  
**Attacker:** ESP32 Marauder V8 (dual-band), a spare Mac as the target  
**Goal:** build a network I fully own, confirm a deauth works, turn on the defense, then find out which attacks still get through it  
**Solved:** Dec 31, 2026  

Everything here runs against a network I built and own, on a subnet isolated from my home network. I never pointed any of it at a neighbor or a public AP. Sending these frames at a network you do not own is illegal, so the whole point was to build one I do own and attack that.

The deauth attack is the famous one, and Protected Management Frames (PMF) is the famous fix for it. I wanted to confirm that myself, but also go one step further: PMF stops the deauth, but does it stop everything? I ran four availability attacks against the same PMF-protected network to find out. The short version is that PMF is necessary but not sufficient.

## Why a separate network, not just a separate SSID

The point of the lab is isolation. I did not want a test SSID that still dumps its devices onto the same network I use, so I put the lab behind its own router.

The trick is double NAT. I ran an Ethernet cable from a LAN port on my home internet gateway into the WAN port of my own router. That makes my router hand out its own subnet, behind its own NAT, separate from the home network. My lab devices live on `192.168.1.x`, my home devices live on `10.0.0.x`, and anything I attack on the lab stays on the lab.

## The router

I used an old ASUS RT-AC1900P, a full dual-band router with a WAN port that does its own NAT and DHCP. That part matters for isolation: a cable modem or a plain access point (I had both on hand) cannot hand out a separate subnet, so the lab would have landed on my home network instead of behind its own NAT.

## Building the network

1. **Factory reset the ASUS.** Old unit, unknown settings, so I held reset for about ten seconds to start clean.
2. **Cabled it for isolation.** Ethernet from a LAN port on the home gateway into the ASUS **WAN** port. A LAN port here would have bridged it and killed the isolation.
3. **Logged in and ran the wizard.** Reached the admin page, set a real admin password, and chose Automatic IP for the internet side since the router gets its address from the gateway.
4. **Created the lab networks.** 2.4 GHz `lab-24` and 5 GHz `lab-5`, both WPA2-Personal with AES. I fixed the 5 GHz band to **channel 36**.
5. **Confirmed the isolation.** A device on the lab pulled `192.168.1.159` with its router at `192.168.1.1`, while the router's own WAN address was `10.0.0.53` from the gateway. So the lab device sat behind the router's NAT, not on the home network. That one check was my proof.

![The lab device pulled a 192.168.1.x address, confirming it sits behind the lab router](images/isolation-proof.png)

## Attack 1: deauth, with PMF off

WiFi has management frames that handle joining and leaving. One is the deauthentication frame, which tells a device it is disconnected. Without PMF these frames are not authenticated, so anything on the channel can forge one, the device believes it, and it drops off. Keep sending them and it stays off.

I ran this from the Marauder V8:

1. **Scan APs.** `lab-5` showed up, which was its own milestone since 5 GHz was invisible to the 2.4-only board I used before.
2. **Select `lab-5`** as the target. The Deauth Flood targets the selected AP, so it has to be marked.
3. **Deauth Flood.**

The Mac dropped off `lab-5` almost immediately and reconnected once I stopped. Repeatable every time.

![The V8 running a Deauth Flood against lab-5 on channel 36](images/v8-deauth-flood-lab5.jpg)

## The fix: Protected Management Frames

Now the defense. My router's firmware was too old to list WPA3, but it had a standalone **Protected Management Frames** setting. I set it to **Required** on the 5 GHz band and applied it.

![The lab-5 wireless settings with Protected Management Frames set to Required](images/wireless-settings-pmf-required.jpg)

I reconnected the Mac so it would renegotiate with PMF, then ran the exact same Deauth Flood. This time the Mac stayed connected. The attack did nothing. PMF (also called 802.11w) makes a device ignore forged management frames, so the deauth gets dropped instead of obeyed. It ships as part of WPA3.

## The real question: does PMF stop everything?

PMF protects management frames like deauth. But not every disruption attack uses a protected frame. I left PMF set to Required and tried three more attacks against the same network. To measure them objectively instead of eyeballing a spinner, I ran a continuous `ping` to the router during each one, so the effect shows up as jumps in round-trip time and as dropped packets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pmf-wall-dark.svg">
  <img alt="What PMF stops and what it slips past on lab-5, which has PMF set to Required. A deauth is a management frame, so PMF blocks it. Beacon attacks, meaning the channel-switch and quiet-time attacks, ride unprotected beacon frames, so they get through. The beacon attacks reach my Mac on lab-5 and knock it offline. Assoc sleep reached the client but did nothing." src="images/pmf-wall-light.svg">
</picture>

### Attack 2: Channel Switch

A Channel Switch Announcement normally lets an AP tell its clients "move to a new channel." The catch is that this announcement rides in beacon frames, and beacons are not protected by PMF. So a forged channel-switch can send clients chasing a channel the real AP is not on.

Against PMF-Required `lab-5`, this knocked the Mac off and kept it off the whole time the attack ran, and it reconnected when I stopped. Repeatable. During it, macOS threw a few tells: a security-mismatch warning (the forged beacons advertised bogus parameters), a stuck "connecting" spinner, and finally "the Wi-Fi network lab-5 could not be joined."

![macOS showing a security-mismatch warning during the channel-switch attack](images/channel-attack-security-mismatch.png)

So a channel-switch attack gets past PMF where a deauth cannot, because it rides the unprotected beacon path.

### Attack 3: Quiet Time

The Quiet element is a legitimate beacon field that tells clients to stop transmitting for a stretch, meant for things like radar avoidance. Forge it and you can suppress a client's traffic. Beacon-based again, so PMF does not cover it.

This one is messier than the channel switch. It took 20 to 60 seconds to bite and felt intermittent, but the ping told the real story: a run of 66 consecutive request-timeouts in the middle of the capture, 57.5% packet loss overall, with normal 2 to 6 ms replies before and after. So while it was actually biting it cut the link completely. It just ramps in slowly and recovers messily rather than dropping the connection cleanly.

![A ping to the router during the Quiet Time attack: normal replies, then a block of timeouts, then recovery](images/quiet-time-ping-loss.png)

### Attack 4: Assoc Sleep

This one spoofs power-save frames on the client's behalf, telling the AP the device went to sleep so the AP should buffer its traffic. If it works, the client stalls.

It did not work here. The ping ran 90 for 90, 0% packet loss, with only some latency jitter I would not confidently attribute to the attack over normal air. A current macOS client on 5 GHz simply did not honor the spoofed sleep state. An honest negative, and a useful one: not every named attack lands.

## Results

All four run against the same `lab-5` with PMF set to Required:

| Attack | Result |
| --- | --- |
| Deauth Flood | Blocked. PMF does its job. |
| Channel Switch | Clean knock-off, repeatable. Gets past PMF. |
| Quiet Time | Full outage while active (57% packet loss), slow to engage, messy recovery. Gets past PMF. |
| Assoc Sleep | No measurable effect. Link stayed up. |

So PMF closes the easy, famous door (deauth) and leaves the beacon-based attacks open. That is the real lesson of the lab for me: turning PMF on is necessary and it clearly helps, but it is not a complete answer to availability attacks.

One honest caveat on the disruptive ones: the channel-switch in particular was messy to clean up. A couple of devices needed their WiFi password re-entered, and an older Mac would not rejoin until a full reboot, even after I stopped the attack and power-cycled the router. The newer Mac recovered on its own.

## How you defend against it

- **Turn on PMF.** On a modern router that means WPA3, or WPA2/WPA3 mixed mode. On older gear like mine there may be a direct PMF setting you can set to Required. It stops the deauth outright, which is the most common attack, so it is worth doing.
- **Understand its limit.** PMF protects management frames, not beacons, so beacon-based attacks like channel-switch and Quiet Time can still disrupt you. There is no simple client-side toggle that fixes those. They are a known gap in the standard.
- **Treat availability as the weak spot.** WiFi confidentiality (your traffic staying private) holds up far better than WiFi availability (staying connected at all). Anyone on your channel can still cause disruption. For anything that genuinely cannot tolerate being knocked offline, wire it.

## Mistakes I actually made

**I almost wrote Quiet Time up as "just laggy."** By feel it seemed like intermittent lag. The ping is what corrected me: it was a genuine, total outage while active, not mild lag. I would have undersold the result if I had trusted the subjective feel instead of measuring it.
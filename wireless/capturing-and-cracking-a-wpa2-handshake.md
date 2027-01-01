# Capturing and cracking my own WPA2 handshake

**Lab:** my own isolated test network (an ASUS router behind my home gateway, separate subnet)  
**Category:** Wireless / WPA2  
**Attacker:** ESP32 Marauder V8 (dual-band) for the capture, MacBook for the crack  
**Goal:** sniff my own WPA2 handshake out of the air and recover the passphrase offline  
**Solved:** Dec 31, 2026  

Everything here is against a network I built and own, on hardware I control, on a subnet isolated from my home network. I never pointed any of this at a neighbor or a public AP.

This one is different from the [deauth and channel-switch work](which-wifi-attacks-get-past-pmf.md) I did on the same lab. Those are availability attacks: knock the connection down. This is a credential attack: can I recover the actual WiFi password just by listening. The short answer is yes, if the password is weak, and the whole thing took about a minute of cracking.

## How WPA2 lets you do this at all

When a device joins a WPA2 network, it does a 4-way handshake with the router. That handshake does not send the password. It only proves both sides know it. But the handshake is sent in the clear, and it contains enough material that an attacker who captures it can sit offline and test password guesses against it, one at a time, until one matches.

So the attack is two parts: capture the handshake, then guess the password against it. The capture is quick. The guessing is where a weak password dies and a strong one survives.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/handshake-flow-dark.svg">
  <img alt="The capture-to-crack pipeline. My Mac on lab-5 does a 4-way handshake, which the Marauder V8 sniffs off the air as EAPOL frames and saves to its SD card as capture.pcap. Nothing captured is the password itself, only proof of it. aircrack-ng or John the Ripper then guess and check against the capture, fed by a rockyou wordlist or a mask pattern, millions of guesses, until a guess matches and the WiFi password is recovered. A weak password falls in seconds, a strong one would not." src="images/handshake-flow-light.svg">
</picture>

## The setup

- The AP: my lab 5 GHz SSID, WPA2-Personal with AES, on channel 36.
- The client: a MacBook connected to that SSID.
- The capture tool: the Marauder's EAPOL/PMKID scanner, which writes a `.pcap` to its microSD card.
- The crack tools: `aircrack-ng` and John the Ripper on the MacBook (both from Homebrew).

EAPOL is the name for the frames that carry the handshake. "Catch EAPOL" and "catch the handshake" mean the same thing.

## Steps

### 1. Point the sniffer at the right channel

On the Marauder I selected my lab AP (General > Select APs), then started **Sniff > EAPOL/PMKID Scan**. The one thing that matters here: the sniffer listens on a single channel when channel-hopping is off, so it has to be parked on the AP's actual channel. My 5 GHz SSID is on channel 36, so the sniffer had to sit on 36. (See the mistakes section, I lost a few minutes here.)

### 2. Force a handshake

A handshake only happens when a device joins. Rather than wait, I made my own client reconnect: on the MacBook I turned WiFi off, waited a few seconds, and turned it back on. It rejoined the lab AP and the 4-way handshake went over the air, where the Marauder recorded it. I did this a couple of times to be safe.

### 3. Pull the capture off the card

The Marauder is not a USB drive when you plug it in, it comes up as a serial device, so you cannot browse its files that way. I pulled the microSD card, put it in a card reader on the Mac, and copied the `.pcap` to a working folder.

### 4. Confirm the handshake is actually there

Before trying to crack anything, I checked that the capture had a usable handshake:

```
aircrack-ng ~/wifi-lab/capture.pcap
```

It listed one network, my lab 5 GHz SSID, with **(1 handshake, with PMKID)** next to it. The PMKID is a bonus: a short fingerprint of the same password-derived key, which some APs include in the first handshake message, and it cracks the same way a handshake does. So one capture gave me two independent paths to the same password. I cracked the handshake; the PMKID just came along.

### 5. Crack it with a wordlist

The standard first move is a wordlist attack against `rockyou.txt`, a list of about 14 million real passwords leaked in an old breach. If a password is common, it is in there.

```
aircrack-ng -w rockyou.txt -b <AP-BSSID> capture.pcap
```

It printed **KEY FOUND! [ password123 ]** at guess 1,526 out of 10.3 million, in under a second. `password123` is near the top of rockyou because it is one of the most reused passwords on earth, which is exactly why a wordlist finds it instantly.

![aircrack-ng cracking the captured handshake: KEY FOUND, password123, at guess 1,526 of 10.3 million in under a second](images/handshake-key-found.png)

### 6. Crack it a second way, with a mask

A wordlist only tries passwords someone has already seen. A mask attack instead describes the password's *shape* and generates every candidate that fits it. The placeholders are `?d` for a digit, `?l` for a lowercase letter, `?u` uppercase, `?s` symbol, and literal text stays literal.

I planned to use hashcat for this, but its capture-conversion helper (hcxtools) is Linux-only on Homebrew, so I used John the Ripper's jumbo build instead, which does the conversion and the mask on macOS:

```
wpapcap2john capture.pcap > wpa.hash
john --mask='password?d?d?d' wpa.hash
john --show wpa.hash
```

The mask `password?d?d?d` means "the word password followed by three digits," which is only 1,000 candidates. John landed on `password123` in zero seconds. Same answer, a different technique.

![John the Ripper landing the same password, password123, with a mask attack on the lab-5 handshake](images/john-mask-crack.png)

## Why the weak password fell and a strong one would not

Cracking WPA2 is pure guessing, and WPA2 slows every guess down on purpose (the password is run through 4,096 rounds of hashing). On my MacBook's CPU that is only a few thousand guesses a second. So the only question is how many guesses it takes.

`password123` fell for two reasons at once: it is a known rockyou entry, and it has a predictable structure (a word plus digits). Either weakness alone is fatal.

A long random passphrase has neither. If you tried to brute-force a truly unknown 11-character mix of letters and digits, that is roughly 10^17 guesses, which is on the order of hundreds of thousands of years on a laptop and still thousands of years on a serious GPU rig. The attack does not get stronger, the password just runs it out of time.

## Mistakes I actually made

**I parked the sniffer on the wrong channel.** My first capture attempts caught nothing, and I assumed 5 GHz capture was just flaky on this board. It was not. The sniffer was listening on a different channel than the one my AP was on, so it never heard the handshake. The moment I set it to channel 36, where my 5 GHz SSID lives, it caught the handshake on the first try. The lesson: a non-hopping sniffer only hears the channel it is parked on, so match it to the target AP.

**I reached for hashcat first and hit a wall.** hashcat itself installs and runs fine on my Mac. What does not install is hcxtools, the little utility that converts a capture into hashcat's input format, which is Linux-only on Homebrew. That is an easy thing to misread as "hashcat doesn't work on Mac." It does, the converter is the piece that doesn't. John the Ripper does the whole job natively, so I used that.

## How you defend against this

- **Use a long, random passphrase.** This is the one that matters. Length and randomness are what make both the wordlist and the brute force run out of road. A passphrase like `password123` is the worst case; a long random one is effectively uncrackable this way.
- **The handshake capture itself cannot really be prevented.** It is sent in the clear by design, and an attacker can force a reconnect to grab it. So the defense is not "stop the capture," it is "make the captured handshake useless to crack," which comes back to password strength.
- **WPA3 helps, but it is not magic.** Its SAE handshake is built to stop this offline-guessing attack against a captured exchange. Two catches worth knowing: running WPA2 and WPA3 together (transition mode) lets an attacker force a device back down to WPA2 and crack it the old way, and SAE has had side-channel research (Dragonblood) that clawed back some offline guessing. WPA3-only closes the downgrade path. On a WPA2 network, the passphrase is the whole defense.

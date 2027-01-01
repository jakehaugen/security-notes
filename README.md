# Web Security Notes

I'm a [product designer](https://jakehaugen.com) learning how web apps break so I
can help build ones that don't, and exploring ethical hacking more broadly as I go.
Most of these are my writeups from the
[PortSwigger Web Security Academy](https://portswigger.net/web-security), with the
occasional hardware experiment on my own gear. I'm keeping them public to track my
own progress and share what I pick up along the way.

Every writeup is in my own words. I explain the vulnerability plainly, show the
exact payloads that worked, own the mistakes I made getting there, and leave a
reusable template at the end. If any of it helps someone else starting out, great.

> The web writeups here are tested only inside PortSwigger's own intentionally
> vulnerable training labs. Any hardware experiments are done on my own devices,
> at home. Nothing here touches anyone else's systems.

## Writeups

### SQL injection
- [UNION attack, listing the database contents](sql-injection/union-attack-listing-database-contents.md) (Dec 17, 2026)
- [Blind SQL injection with conditional responses](sql-injection/blind-sqli-conditional-responses.md) (Dec 17, 2026)
- [Blind SQL injection with conditional errors](sql-injection/blind-sqli-conditional-errors.md) (Dec 18, 2026)
- [Visible error-based SQL injection](sql-injection/visible-error-based-sqli.md) (Dec 18, 2026)
- [Blind SQL injection with time delays and information retrieval](sql-injection/blind-sqli-time-delays.md) (Dec 19, 2026)
- [Blind SQL injection with out-of-band (OAST) interaction](sql-injection/blind-sqli-oob-interaction.md) (Dec 19, 2026)
- [Blind SQL injection with out-of-band data exfiltration](sql-injection/blind-sqli-oob-data-exfiltration.md) (Dec 19, 2026)
- [SQL injection with filter bypass via XML encoding](sql-injection/sqli-filter-bypass-xml-encoding.md) (Dec 19, 2026)

### Authentication
- [Username enumeration via different responses](authentication/username-enumeration-via-different-responses.md) (Dec 21, 2026)
- [Username enumeration via subtly different responses](authentication/username-enumeration-via-subtly-different-responses.md) (Dec 21, 2026)
- [Username enumeration via response timing](authentication/username-enumeration-via-response-timing.md) (Dec 21, 2026)
- [Broken brute-force protection, IP block](authentication/broken-brute-force-protection-ip-block.md) (Dec 21, 2026)
- [2FA simple bypass](authentication/2fa-simple-bypass.md) (Dec 24, 2026)
- [Username enumeration via account lock](authentication/username-enumeration-via-account-lock.md) (Dec 25, 2026)
- [Broken brute-force protection, multiple credentials per request](authentication/broken-brute-force-protection-multiple-credentials.md) (Dec 25, 2026)
- [Password reset broken logic](authentication/password-reset-broken-logic.md) (Dec 27, 2026)
- [2FA broken logic](authentication/2fa-broken-logic.md) (Dec 27, 2026)
- [Brute-forcing a stay-logged-in cookie](authentication/brute-forcing-a-stay-logged-in-cookie.md) (Dec 27, 2026)

### Physical / RFID
- [Cloning a MIFARE Classic membership card](physical/cloning-a-mifare-classic-membership-card.md) (Dec 19, 2026)
- [Four of my own cards, from no security to real crypto](physical/four-cards-security-spectrum.md) (Dec 20, 2026)
- [What a library book's RFID tag holds](physical/library-book-rfid-tag.md) (Dec 20, 2026)

### Wireless
- [Knocking my own devices off WiFi with a deauth](wireless/deauthing-my-own-devices.md) (Dec 20, 2026)
- [Which WiFi attacks get past Protected Management Frames](wireless/which-wifi-attacks-get-past-pmf.md) (Dec 31, 2026)
- [Capturing and cracking my own WPA2 handshake](wireless/capturing-and-cracking-a-wpa2-handshake.md) (Dec 31, 2026)
- [What WiFi probe requests leak](wireless/what-wifi-probe-requests-leak.md) (Dec 31, 2026)
- [Watching my own WiFi attacks from the defender side](wireless/watching-wifi-attacks-from-the-defender-side.md) (Dec 31, 2026)

### Coming next
As I get through more of the Academy, I'll add writeups under each topic:
- `access-control/`
- `path-traversal/`
- `command-injection/`
- `xss/`

## Reusable notes
- [SQL injection payload cheatsheet](payloads/sql-injection.md)

## About me
Product designer (ex-MetaMask / ConsenSys) moving into application security. I've
spent years designing how people interact with sensitive systems. Now I'm learning
how those systems get attacked.

I'm learning the fundamentals by hand so I can direct and check AI tools, and go
deep on the business logic and trust problems that don't automate.
([More on that here.](WRITING-NOTES.md#why-i-learn-the-fundamentals-by-hand))

Portfolio: [jakehaugen.com](https://jakehaugen.com)  
LinkedIn: https://www.linkedin.com/in/jakehaugen/

---
_Learning in public. Corrections and suggestions always welcome._

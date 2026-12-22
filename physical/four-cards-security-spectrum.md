# Four of my own cards, from no security to real crypto

**Setup:** a Flipper Zero and a handful of cards from my own wallet and a drawer at home  
**Goal:** read each one, see where it sits on the security spectrum, and understand
why the strong ones can't be copied the way the weak ones can

> Everything here was done on my own cards and my own gear, at home. I never tested
> anything against a real reader, door or payment terminal, and I never tried to
> use a copy of anything. This is about understanding how these systems work. All
> UIDs and card data are masked below.

---

## The one idea

I [cloned a MIFARE Classic arcade
card](cloning-a-mifare-classic-membership-card.md) with the Flipper. That made me
want to know where the line is. What can a $30 gadget copy,
what can't it, and why?

So I read four cards back to back: a debit card, a credit card, an old hotel key,
and the arcade card from before. They land in three different places:

- **No security.** The card hands out a fixed number to anyone who asks.
- **Broken security.** The card has crypto, but the crypto fell years ago.
- **Real security.** The card has crypto that still holds, so a read gets you
  almost nothing.

Here is what each one actually showed me.

---

## 1. The debit card: real crypto, fixed identity

I read my debit card and got the card type and a UID, then a wall. The important
line in the dump was the card type: it speaks ISO 14443-4, the protocol smart
cards use to answer commands. My arcade card was plain MIFARE Classic memory you
can dump. This one is a small computer that only answers the right questions.

The card number, expiry and anything that could spend money live inside the card's
EMV payment application (the Visa or Mastercard program running on the chip), which
only responds to the correct commands. The Flipper never gets there. That is how it
should work.

Worth being precise about what "protected" means here, because it's the opposite of
the arcade card. A real payment terminal can read the card number and expiry, and on
most cards those come back unencrypted, since they're printed on the front anyway.
What the chip won't hand over is the part that actually authorizes a payment: each
tap, it signs the amount, a counter and a random challenge with a key that never
leaves the chip, and that signature is different every time. So the number alone
can't make a chip payment, and a recording of one tap can't be replayed. The arcade
card's weakness was "the number is readable and the reader trusts the number." EMV
assumes the number is readable and refuses to trust it, asking the chip to prove
itself instead. Same threat, opposite design choice.

One thing I could see, and it turned out to be the interesting part: the UID was
the same every time I tapped. So I read my credit card to compare, and its UID
changed on every single tap.

That difference is a privacy choice, not a payment one. The UID plays no part in
approving a purchase. But a card with a fixed ID can be recognized by any reader
that powers it up, the same way a cloned office badge is recognized. A randomizing
UID exists to stop exactly that kind of tracking. Same card category, two different
answers, and the only reason is which chip the bank happened to issue.

It also means this: the UID is readable with no key at all, it's the one piece a
lazy system might trust, and on the fixed-UID card it never changes. Hold that
thought.

---

## 2. The hotel key: real crypto, but a door I can't see

This was the one that taught me the most. It read as a MIFARE Ultralight C, and
the Flipper got **10 of 48 pages** before it hit "password-protected pages."

Ultralight C splits its memory into 48 small pages. A setting on the card says
"everything from this page on needs authentication," and the Flipper read up to
that line and stopped. The open pages held:

- the UID and its checksum bytes
- the lock bits, all clear, so nothing had been permanently frozen
- a short run of data in the hotel's own format: a length byte followed by about
  ten bytes that weren't plain text and weren't standard NDEF, so most likely the
  lock vendor's own encoding of something like a room or a stay. I only had one
  card, so I couldn't tell which bytes mean what.

Then the locked region. The difference from the arcade card matters here. MIFARE
Classic uses a cipher called Crypto-1 that was broken in 2008, which is why the
Flipper recovered all 32 keys on the arcade card. Ultralight C uses 3DES with a
back-and-forth challenge, and there's no shortcut for that. The Flipper tried the
factory-default key, it didn't work, and 10/48 is the card telling me the hotel
changed the key. The crypto did its job.

So I asked myself the obvious question: could this be cloned? And the honest answer
is that it depends entirely on something I can't see, the reader on the door.

- If the reader runs a real challenge, no. I have 10 of 48 pages and no key. A copy
  of the open pages can't answer a challenge it doesn't hold the key for.
- If the reader only reads the open pages and trusts them, then the strong 3DES
  key is sitting there unused, and everything the reader looks at is already in my
  hands.

I couldn't test which one this hotel is, and I wasn't going to try against a real
door. But that uncertainty is the finding. The card can be strong and the system
around it still weak, and you can't tell from the card alone.

---

## 3 and 4. The arcade card and prox fobs: for reference

The [arcade card](cloning-a-mifare-classic-membership-card.md) is the broken-crypto
middle: real encryption, long since defeated, default keys left in place, copied with
no real effort. Older 125 kHz prox fobs are the no-security end: a fixed number
shouted to any reader, nothing to crack at all. I wrote the arcade one up on its
own, so I won't repeat it here.

---

## What happens when the card can't be copied

The hotel key sent me reading, because "you can't clone it" is clearly not the end
of the story. Real access-control assessments run into strong cards all the time,
and the people doing them don't just give up. Everything below is what I read up
on, not something I did. I'm putting it here because it reframed how I think about
all four cards.

The pattern is always the same: when the card is solid, stop attacking the card and
look at the system around it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/access-control-flow-dark.svg">
  <img alt="A badge tap goes through a chain: a strong card whose crypto holds, the reader that checks it, the cable it reports over with no authentication, and the controller that opens the door. Four ways around it that never break the card: a relay forwards the live card, a downgrade uses an old weak card the reader still accepts, an ESPKey implant on the cable replays the decoded ID, and tailgating just follows someone in. These are from my reading, not something I did." src="images/access-control-flow-light.svg">
</picture>

- **Downgrade.** Many readers accept more than one kind of card at once, because a
  building is halfway through upgrading and the old cards still need to work. If a
  reader takes a strong card *and* an old weak one, you clone the weak one and the
  strong cards may as well not exist. A common version is a reader that falls back
  to trusting just the UID, which, as above, is the one piece you can read with no
  key. The expensive crypto is intact and completely stepped around.
- **Relay.** Instead of copying the card, forward it live. One device next to the
  real card, another at the door, radio relayed between them, so the genuine card
  answers the door's challenge in real time from across the building. It beats the
  crypto because the real card is doing the math.
- **Attack the wire, not the card.** This is the one I found most interesting. The
  reader on the wall doesn't actually unlock the door. It reads the card and sends
  the result down a cable to a separate controller (usually hidden on the secure
  side), and that controller opens the door. A small implant called an ESPKey
  splices onto that cable, between the reader and the controller. The reader does
  all of its crypto correctly, then sends the result over an old protocol (Wiegand)
  with no authentication, and the implant records every badge that works. Note what
  it captures: not the card's secrets, but the reader's *output* about the card, the
  decoded ID it reports after the crypto is already done. And because the implant is
  on the wire, it can also replay that ID back to the controller later, with no card
  present at all. The card and the reader both did everything right. The weak point
  was the cable between the reader on the wall and the controller that actually
  unlocks the door. The catch is that it takes a brief moment of hands-on access to
  the reader to splice it in, so in practice it's paired with getting through the
  front door some other way first.
- **Just walk in.** The one that keeps showing up in real assessments has nothing
  to do with cards at all. Tailgate behind someone, carry a big box so a person
  holds the door, wear a hi-vis vest and look like maintenance, or ask a friendly
  employee to badge you through "because my card's acting up." If the goal is to get
  inside, the card is often the hard way and a person holding a door is the easy
  one. The strongest crypto on the badge does nothing about this.

I keep coming back to the wire one. It lines up with the thing I actually saw on
the hotel card: the security I care about wasn't really in the chip, it was in a
part of the system I couldn't inspect.

---

## What I take from it

- **"It's a chip card" tells you almost nothing.** My debit card and the arcade
  card are both chip cards. One is uncopyable, one fell to a cheap gadget. The
  question is which crypto, and whether it's still standing.
- **The readable part is where the trouble is.** On every card, the piece anyone
  can read with no key is the UID. Every weak design I ran into trusts exactly that
  piece.
- **The real security often lives where you can't see it.** The hotel card looked
  strong and may well be. Whether it actually protects the door comes down to the
  reader and the wiring, not the card in my hand.

That last point is the part I want to get good at. I spent fifteen years designing
the in-between flows: the migration path, the fallback, the "support the old thing
while we roll out the new thing." That seam is exactly where downgrade problems
live, and it's the same shape as the business-logic bugs I'm learning to find on
the web. The strong mechanism is fine. The gap is that the system also accepts a
weak one, and someone gets to choose.

---

## How you'd defend these

- **Don't trust the UID on its own.** It's readable with no key and, on a magic
  card, writable too. Access should turn on something the card can prove with
  crypto, not a number it just presents.
- **Turn off the downgrade path.** If you've moved to strong cards, stop the reader
  from accepting the old weak format or a bare UID. Backward compatibility left on
  is backward compatibility an attacker gets to use.
- **Protect the link behind the reader.** The reader doing good crypto doesn't help
  if it reports the result over an unauthenticated wire. Use readers and
  controllers that authenticate to each other (OSDP with secure channel, for
  example), not legacy Wiegand in the clear. Add tamper switches that alarm when a
  reader is pulled off the wall, and mount readers in view of a camera or on the
  secure side where you can.
- **Remember the card is only part of it.** None of the card crypto stops someone
  tailgating through a held-open door. The defenses there are people and process:
  training, mantraps or turnstiles that only let one person through, and a culture
  where it's normal to ask a stranger to badge in themselves.
- **Match the card to the stakes.** MIFARE Classic for arcade credits is
  reasonable. The same chip on an office door is not. Spend the security where the
  loss would actually hurt.

---

### Notes

Everything hands-on here was reads of my own cards, at home, nothing tested against
a live reader. The downgrade, relay and ESPKey sections are things I read about,
clearly out of my own hands-on range for now, included because they changed how I
read the four cards I did have. If I've gotten a detail wrong, I'd genuinely like
to know.

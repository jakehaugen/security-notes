# Cloning a MIFARE Classic membership card

**Target:** a chain arcade membership card (one of my own)  
**Chip:** MIFARE Classic 1k (13.56 MHz)  
**Tools:** Flipper Zero  
**Goal:** see how little it takes to copy a "membership" card, and understand what
the card is actually protecting.

> Everything here was done on my own cards and my own gear, at home. I never
> tested a clone against the business's real readers, and I never changed a value
> to get anything for free. This is about understanding the system, not beating it.
> All card numbers, UIDs and dumps are masked below.

---

## Why this one is interesting

My first instinct with the Flipper was the classic 125 kHz badge drill: read a
prox fob, emulate it, done. But the card that taught me the most was a 13.56 MHz
one, because it *seems* secure and isn't.

Two kinds of contactless card sit on opposite ends of a spectrum:

- **Old 125 kHz prox cards** have no security at all. They shout a fixed ID number
  to any reader that powers them up. Nothing to crack.
- **A real bank card** (EMV) has modern crypto. When I read my debit card with the
  Flipper, it saw the card type and a UID and then hit a wall. The card number,
  expiry, anything that could spend money, all of it stays locked behind keys the
  Flipper doesn't have. That's how it should work.

MIFARE Classic sits in the dangerous middle. It *has* encryption, so everyone
treats it as safe, but the encryption has been broken since 2008. My arcade card
is a perfect example, and so are a lot of office doors, gyms and transit systems
still in service today.

---

## How the system actually works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/mifare-clone-flow-dark.svg">
  <img alt="The reader knows a member only by a card ID that copies perfectly, so a genuine member's card and a Flipper clone present the same account ID and the reader can't tell them apart. The reader trusts the ID, the business backend looks it up, and it resolves to that member's account with their balance and membership. I only cloned my own card; nothing here ties the ID to a person, and I did not test emulating the clone back to a reader." src="images/mifare-clone-flow-light.svg">
</picture>

- **On the card:** just an account ID, stored as plaintext. It's "protected" by
  encryption keys, but those keys are the same on every card they issue, so the
  protection is meaningless once anyone has the keys (and everyone does).
- **On the backend:** my actual balance and membership record, stored on their
  server and tied to that ID. That part is *not* on the card and is *not* shared.

The security model rests on one assumption: only the genuine card can present
this ID. A $30 Flipper reads the ID in two seconds and replays it, so that
assumption doesn't hold.

The important realization: my balance was **not** on the card, so this isn't
"edit a byte for free credits." The card is just an ID that points at my account.
The weakness is "impersonate a member," the same problem a cloned office badge
creates.

---

## Step 1. Read the card

NFC app, **Read**, card held flat against the back of the Flipper. A couple of
seconds and it came back with:

```
MIFARE Classic 1k
UID: XX XX XX XX
Keys found: 32/32
Sectors read: 16/16
```

Here's what that screen is telling me. A MIFARE Classic 1k has 16 sectors, each
locked by two secret keys, 32 in total. The Flipper recovered **every single
one** and read the **entire card**.

It can do that because the cipher (Crypto-1) is broken, and because deployments
almost always leave the factory-default keys in place. The Flipper tries a
dictionary of known keys first, and where that fails it uses the "nested" attack
that exploits the broken crypto to recover the rest. The card was supposed to be
protected. It wasn't.

Pulling the full dump makes the "default keys" part concrete. Every sector ends
with a trailer block that holds its keys, and on this card they were all the same
factory default:

```
Block 3:  FF FF FF FF FF FF  07 80 69  FF FF FF FF FF FF
          \__ Key A ______/  (access)  \__ Key B ______/
          Key A and Key B are both FF FF FF FF FF FF, the factory default.
```

That trailer repeats, byte for byte, for all 16 sectors. And the card is almost
entirely empty: only one sector held any real data (three short blocks), and every
other block was `00 00 00 ...`. So the whole "membership" is a handful of bytes
sitting in one unlocked-by-default sector.

![Full card dump. Every sector trailer is the factory-default FF key, and only one sector holds any data; the UID and data blocks are masked here.](images/dump-redacted.png)

---

## Step 2. Clone it (emulate)

**Save** the card, then **Saved > that card > Emulate**. The Flipper now broadcasts
that card's full identity. Held near a reader, it is the card. No physical copy
needed, no magic card to write to. That is already a working clone.

Nothing stopped me. The card had no way to prove it was the real one. That is the
actual vulnerability, not the Flipper.

---

## Step 3. Reverse-engineer the format with a diff

I had two cards from the same system, so I read both `.nfc` dump files on my Mac
and diffed them:

```
diff card1.nfc card2.nfc
```

Only three things differed between two different members' cards:

```
< UID: XX XX XX XX
> UID: YY YY YY YY

< Block 0: XX XX XX XX ...   (contains the UID)
> Block 0: YY YY YY YY ...

< Block 5: <16 ASCII digits, card 1>
> Block 5: <16 ASCII digits, card 2>

< Block 6: <8 ASCII digits, card 1>
> Block 6: <8 ASCII digits, card 2>
```

Everything else, including every sector trailer that holds the keys, was
**identical**. That sameness is itself a finding: the entire system trusts the same
keys across every card it issues.

---

## Step 4. Decode the plaintext

The differing blocks were all bytes in the `30`-`39` range, which is ASCII for the
digits 0-9. So the "data" on the card is just numbers stored as plain text. I
decoded a block on my Mac to confirm:

```
echo "3737...masked..." | xxd -r -p; echo
```

Block 5 came out as a plain 16-digit number, and Block 6 as a shorter one. No
encryption on the part that matters. Neither number matched the one printed on the
physical card, so my best read is that both are internal IDs the system uses to
recognize a card, sitting on the chip in the clear. I didn't dig further to pin
down exactly what each one is, and I don't need to: the point is they're readable
plaintext.

Full picture I ended up with:

- **Block 0:** UID (chip-level, read-only on genuine cards)
- **Block 4:** a plaintext number that was the *same* on both cards (a shared
  system or program ID, I'd guess)
- **Block 5:** a 16-digit identifier (plaintext, differs per card)
- **Block 6:** a shorter identifier (plaintext, differs per card)
- **Everything else:** empty, and every sector locked with the same default keys

---

## Mistakes I actually made

**A bad read looked like good security.** My first scan of the second card came
back `UID: none, Keys 0/10, Sectors 0/5` and I assumed the card was locked down with
non-default keys. It wasn't. The card had just slipped off the antenna mid-read.
Held still, it read perfectly. Worth remembering: "it failed" and "it's secure" are
not the same thing, and the fix is often just better placement.

---

## This is not new

I want to be clear that I did not discover anything here. MIFARE Classic's Crypto-1
cipher was publicly broken in 2008, and cloning these cards is one of the most
documented attacks in the field. The Boston MBTA CharlieCard is the same chip with
the same flaw, written up for years. If anything, that is the point: a 17-year-old,
well-known weakness is still shipping in cards people tap every day.

Worth noting that this probably isn't an old system nobody touched. MIFARE Classic
is still manufactured and sold today, because it's the cheapest contactless card
there is. A place like an arcade usually buys a turnkey card system and takes
whatever chip comes with it, and for low-stakes stuff like arcade credits that's a
reasonable call, the worst case is someone copying a few dollars of play. It stops
being reasonable when the same cheap chip guards an office door or a hotel room,
and plenty of those still run it too. The question isn't "is it a chip card," it's
"what's behind the lock, and is the lock worth anything."

- [Operation Charlie: hacking the MBTA CharlieCard](https://medium.com/@bobbyrsec/24ea9f0aaa38) (same chip, same flaw)
- [Flipper docs: recovering MIFARE Classic keys (mfkey32)](https://docs.flipper.net/nfc/mfkey32)

---

## How you defend against it

- **Stop using MIFARE Classic.** Move to cards with modern crypto (MIFARE DESFire
  EV2/EV3, or iCLASS SE). This is the real fix. Crypto-1 cannot be patched; it's
  broken by design.
- **If you're stuck with it, at least change the keys.** Leaving factory-default
  keys in place is what makes the attack instant. Custom keys raise the bar (the
  attacker needs the heavier nested/hardnested attack), though a determined one can
  still get in.
- **Don't trust the card ID alone.** If the card is just a plaintext number the
  reader trusts, anyone can replay it. Tie access to something the card can prove
  cryptographically, not just present.
- **Watch the UID, too.** Some systems "fix" this by checking the UID, but magic
  cards let you write any UID you like, so UID checks alone don't help.

The honest takeaway: the card was never really the security. It's a name tag the
reader trusts, and the system assumes nobody can copy the name tag. A cheap gadget
copies it in seconds. It feels secure because it's a chip card, but it's been
cloneable for 17 years.

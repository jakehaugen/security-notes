# What a library book's RFID tag actually holds

**Target:** the RFID tag in a library book I borrowed on my own card  
**Chip:** NXP ICODE SLIX (ISO 15693)  
**Tools:** Flipper Zero (NFC read only)  
**Goal:** read a library tag and work out how the library's system uses it  

> I did this on a book I borrowed on my own library card, with a Flipper in
> read-only mode. I never wrote to the tag, and the book is the library's property,
> so nothing here changed anything on it. This is about understanding how the system
> works. The UID, the item barcode, and the chip's signature are masked below.

---

I read the tag once and pulled what it already broadcasts to any reader. Here is the whole thing:

![The Flipper read of the library tag. Most of the chip is zeros; the one run of real data is the item barcode (masked here), and the SLIX password and lock fields are all at their defaults.](images/library-tag-read.png)

The UID, the barcode, and the chip's signature are masked, since the barcode identifies a specific item. Everything left visible is either structural or a default value, and the defaults are the interesting part, as the end of this writeup gets into.

## A different chip from a membership card

My arcade cards are MIFARE Classic, which is the "proximity" family: you tap it right on the reader. This library tag is ISO 15693, the "vicinity" family. Same 13.56 MHz, but built for longer range, far enough to wave a stack of books past a reader or walk them through a gate. That range is why you find ISO 15693 in libraries, laundries, ski passes, and anti-theft tags. The UID even tells you the family: it starts `E0`, which is the ISO 15693 prefix, followed by NXP's manufacturer code.

## What is actually stored

Most of the tag is zeros. The one piece of real data, sitting near the front, is a run of ASCII digits: the book's item barcode, the same number printed on the sticker inside the cover. Everything else is empty.

Here is what the read actually gives you, and the shape of each piece:

| Field | What kind of value | Example (masked where it identifies) |
| :--- | :--- | :--- |
| UID | fixed hardware code, 8 bytes | `E0 04 …` (starts `E0` = ISO 15693, `04` = NXP; rest masked) |
| Item barcode | text code, ASCII digits | `3302…` (14 digits; masked) |
| AFI | one byte | `0xD7` |
| EAS | a single yes/no bit, a boolean | on / off (checked out vs on the shelf) |
| Originality signature | cryptographic code, ECC | masked |

The barcode is a code you look up. AFI is a small number that acts like a label. EAS is the clearest case of a boolean: one bit, nothing more, that the gate reads as yes or no. The signature is a code too, but a proof-of-genuineness one from the chip maker, not something the library uses.

So this tag is an ID, the same shape as my arcade cards. It says "I am item number X," and the library's catalog holds the rest: the title, the due date, who has it out. The tag is a label; the database is the brain. A short header around the barcode is the library data-model framing (ISO 28560), which is just a standard way of saying "this field is the primary item identifier."

## Two separate channels: identity and security

The interesting part is that a library tag carries two unrelated things, and they serve two different machines.

1. **Identity** is the barcode. It only means something after a catalog lookup, so it belongs to the checkout desk, which is online and can hit the database.
2. **Security** is a separate yes/no the exit gate reads, with no lookup at all. Two fields handle it.

That split is deliberate. The gate at the door has to judge hundreds of people walking through at normal speed, so it cannot afford a database call per book. It needs a dumb, instant check. The desk, which has time and a network, does the rich work. Identity and security ride on the same tag but never touch each other.

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 55, 'rankSpacing': 85}, 'themeVariables': {'edgeLabelBackground': 'transparent'}}}%%
flowchart TB
    subgraph TAG["The book's tag (ISO 15693)"]
        direction LR
        ID("Barcode<br/>identity")
        SEC("EAS<br/>anti-theft")
    end

    ID -->|read to look up| RW("Checkout desk<br/>online")
    RW --> CAT[("Catalog database<br/>title, due date, borrower")]
    RW -. writes EAS .-> SEC

    SEC -->|checked at the gate| GATE{"Exit gate<br/>EAS active?"}
    GATE -->|yes| ALARM("Alarm")
    GATE -->|no| PASS("Walk through")

    classDef tag fill:#262641,stroke:#7b7bf5,stroke-width:2px,color:#eef0ff
    classDef db fill:#1e2a3a,stroke:#5aa0e0,stroke-width:2px,color:#eaf2ff
    classDef alarm fill:#3a2440,stroke:#d07bc0,stroke-width:2px,color:#ffeaf8
    classDef pass fill:#203a2c,stroke:#5ec48f,stroke-width:2px,color:#eafff2
    class ID,SEC,RW,GATE tag
    class CAT db
    class ALARM alarm
    class PASS pass
```

The barcode goes to the checkout desk and its catalog lookup. The EAS bit goes to the exit gate. The dashed line is the desk writing the EAS bit, the one place the two paths connect, and the gate only ever asks one yes-or-no question.

## AFI, the "who should answer" byte

AFI is the Application Family Identifier, one byte whose job is filtering. When a reader sweeps for tags, it can ask only a given family to respond. That helps in two situations. The everyday one is reading many tags at once: a whole stack of books at the desk or a full return bin, where the reader wants only its own tags and not whatever else is in range. The other is ignoring unrelated ISO 15693 tags a person happens to be carrying, like a ski pass or a laundry chip. Either way, the reader cuts the noise down to its own family.

The byte splits into two halves. The high half names the family (the standard lists transport, financial, identification, item management, and so on). The low half is an application-specific sub-type. The value on this tag uses the proprietary range that sits past the standard list, which vendors are free to define, and library systems are commonly documented to repurpose AFI as a checkout flag, with one value for "on the shelf" and another for "checked out," so a handheld or a gate can read status without a database hit. I should be straight about this: I read one value on one tag and have not watched it change, so the checkout-flag behavior is something I am taking from how these systems are described, not something I confirmed on this card. The way to check it would be to read the tag again after a checkout or a return and see whether the AFI value flips.

Where a library does use AFI this way, it is not just a second copy of EAS. The two can both carry a checked-out state, but they do different jobs for different machines. AFI is a status label for staff tools: a handheld doing shelf inventory, or a return sorter, reading on-shelf versus checked-out at a glance with no catalog lookup. That is handy for catching a book marked checked-out that is sitting on the shelf, misfiled or returned but never scanned in. EAS is only for the exit gate, and it only answers whether to set off the alarm. One speeds up inventory, the other stops theft at the door.

## EAS, the alarm at the door

EAS is Electronic Article Surveillance, the purpose-built anti-theft feature. The chip holds an EAS state, and there is a dedicated EAS command. The gate does not read the UID, the barcode, or anything else. It broadcasts "does anyone here have EAS active?" and listens. A tag that answers triggers the alarm. Checkout turns EAS off, returning the book turns it back on.

What makes it work is that it is a single bit answered fast and at range, with no lookup. That is exactly the right tool for a doorway.

## The soft spot

EAS and AFI can be changed by any compatible reader, unless the tag's EAS password is set and the state is locked. On the tag I read, the EAS password is still the unset default and the lock is off. So nothing on the tag itself would stop a reader from changing that security state.

This is the same pattern that keeps showing up in everything I look at: a security control that only works if someone turned on the protection for it, and often nobody did. The fix is not exotic. Set the EAS password and lock it. The feature exists; it just has to be switched on.

There is also a privacy point that library-RFID critics have raised for years. The long read range, a fixed UID, and a plaintext barcode mean someone with a reader could, in principle, tell what a person is carrying from a short distance. SLIX has a privacy mode, a password that makes the tag stay quiet until it is unlocked, meant to address exactly this. On the tag I read, it is off.

## How a library defends this

- Set and lock the EAS password so the anti-theft state cannot be flipped by any reader.
- Consider the privacy mode so a tag will not broadcast its identity to a stranger's reader.
- Remember the tag is only an identifier. The real record lives in the catalog, so a cloned or altered tag should still reconcile against the database at checkout.

## Why I find this worth noting

What stuck with me here is where the weak point sits. One tag does two jobs, identity and security, read by two different machines, and the problem is not the tag itself but whether the optional protection on the security half was ever switched on.

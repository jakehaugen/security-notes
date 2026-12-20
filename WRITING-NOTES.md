# How I write these

Notes to myself as I learn web security, kept public in case they help someone on
the same path. A few principles I hold myself to, partly so they stay useful to
other people, partly to keep myself honest.

> Everything here is practiced against intentionally vulnerable training
> environments I'm authorized to use, like the PortSwigger Web Security Academy.
> None of it is run against real systems or anyone else's property.

- **First person, plain language.** I write each one the way I'd explain the lab to
  someone sitting next to me. No jargon for its own sake.

- **Everything here is something I actually did.** These are labs I solved myself,
  not walkthroughs I copied. If I reference a technique I haven't worked through
  yet, I flag it as "for later" rather than pretending I've used it.

- **I focus on the why, not just the payload.** The payloads are easy to copy. The
  point of the writeup is the mechanism: what the database is doing, why the attack
  works, and the small details that make it click.

- **The "Mistakes I actually made" section is on purpose.** I keep the wrong turns
  that taught me how the technique really works, because that's where the
  understanding comes from. Reading someone's clean final answer teaches you less
  than watching them figure out why the first three attempts didn't.

- **No live lab URLs or real secrets.** Lab instances and any extracted passwords
  are randomized per session and expire, so nothing here is sensitive.

- **Every writeup ends with the defense.** Finding the bug is half of it. Knowing
  how you'd actually prevent it is the part that matters, so each one closes with
  how to fix it for real.

## How I'm learning

I keep Claude open while I work through each lab. I always take the first action
myself, make my own attempts, and let it coach me when I get stuck or go wrong.
The point isn't to be handed answers, it's to try, fail, and understand why. A lot
of what ends up in the "Mistakes I actually made" sections are the exact spots
where I got stuck and worked back out.

I also draft these writeups with Claude: I solve the lab myself, then we turn my
raw notes into a clean explanation. I read and edit every one before it goes up,
and nothing gets published without my review. Using AI to learn faster is part of
how I work, and I'd rather be open about that than pretend otherwise.

## Why I learn the fundamentals by hand

AI tools already find a lot of routine web bugs, and they'll keep getting better at
it. I'm working through these labs by hand anyway, on purpose. You can't direct a
tool well, or catch it when it's wrong, without understanding what it's doing
underneath.

The fundamentals are the ground floor. Where I'm headed is the work that doesn't
automate well: business logic flaws, multi-step flows that break in the gaps between
screens, and trust questions like what an AI agent should be allowed to do without
asking a person. That's where my design background helps. I've spent years designing
exactly those flows and approval moments from the other side.

I'm a designer moving into security and learning in public. These notes are me
thinking out loud as I go.

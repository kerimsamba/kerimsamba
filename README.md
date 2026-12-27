# Hi, I’m Kerim

I’m a software developer and musician in Scotland. I build tools for practising guitar, training my ears and finding sounds to use in my music.

### [Practice App](https://github.com/kerimsamba/music-practice-app)

Give me fifteen minutes with a guitar and I’ll happily spend all of them playing things I already know. In 2024 I started building a practice app that brings the awkward chord changes back into rotation.

<details>
<summary>Why the “Again” button does two jobs</summary>

If I miss a chord change, I want another go before I put the guitar away. I also want to know if I can still play it tomorrow. **Again** moves the exercise to the back of today’s queue and sets its next review for tomorrow.

![The guitar practice screen showing the next exercise and the return date for offbeat chord changes](images/practice.png)

</details>

### [Mixing Game](https://github.com/kerimsamba/mix-by-ear)

Listen to a mix, then try to recreate it with six faders. The right positions change every round, so I can’t learn the answer by sight.

<details>
<summary>What if every instrument is 3 dB too loud?</summary>

The balance is spot on. The game shows each instrument’s level error, then subtracts the average error to show how the instruments sit together. In this round the keys are too loud and the percussion is too quiet.

![Relative balance chart with keys well above centre and percussion well below](images/balance.png)

</details>

### [Sample Digger](https://github.com/kerimsamba/archive-sample-digger)

A file called `track03.mp3` tells me very little a month later. I built a way to search Internet Archive audio and save the source and licence details alongside each sample.

<details>
<summary>What happens when the licence fields disagree?</summary>

In this fictional shipyard recording, one field says CC0 and another says “For personal use only”. Sample Digger shows both, flags the conflict and marks the result **Unknown**.

![Sample Digger showing conflicting metadata for a fictional 1932 recording from a Clyde shipyard](images/sample-digger.png)

</details>

---

I use Claude Code and Codex extensively to write, test and review code.

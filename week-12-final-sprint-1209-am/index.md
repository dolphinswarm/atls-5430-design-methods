---
title: "Final Sprint: 12:09 am"
description: Week 12 · A song about my own songwriting process, told as a design process
---

[← All weeks](../)

**Contents**

<!-- prettier-ignore -->
* TOC
{:toc}

## 📝Brief

_For the final design sprint, create a **narrative artifact** (media that tells a story) about your understanding of your own design process, through a lens of personal reflection. It will likely be a story about designing or creating a project, either from this class or from personal experience. It could be a short film, a zine or comic, an interactive web page, a slide presentation, a short game, performance art, immersive musical theater, or some other narrative format._

_Time it for a **3-4 minute presentation**. Ideally, it covers the basic flow of the Design Method from the semester:_

1. _Empathy_
2. _Definition_
3. _Ideation_
4. _Prototyping_
5. _Testing_
6. _Assessment_

_Final presentations are offsite at Wild Provisions Beer Project, during the last class period (12/2, 5:20-7:50 pm)._

## 🪕The Story: "12:09 am" - A Song About My Own Songwriting Process

<!-- TODO: recording or video of the 12/2 performance -->

|                  |                                                          |
| ---------------- | -------------------------------------------------------- |
| **Key / tuning** | B minor · Double C tuned down a half step (f# B F# B C#) |
| **Tempo**        | 104 BPM, 4/4                                             |
| **Length**       | 97 bars, about 3:44                                      |

<!--
Outline (hidden on the live site):
- What the song is: my own songwriting process, as a design process. Songwriting = designing music for myself, so I'm the user.
- Original song on banjo, performed live with audio-reactive TouchDesigner visuals.
- The title: an analog clock at 12:09 can't say am or pm, so the title has to. At 12:00 the hands are pressed together like praying hands; at 12:09 they've just started to come apart.
- The ending loops back to 12:09 the next night: the process keeps going.
-->

I decided to tie in the song with my final for ATLS 5660: Creative Code, and have them work in tandem. For that class, my final project is a tech demo of projection-mapping onto my banjo while I play it; the idea is to use an Orbbec Femto Bolt TOF/IR camera to track the banjo's position and orientation, and then use TouchDesigner to project onto it in real time. Ableton is also used to "power" the song, used for backing tracks, live effects, and connecting directly to TouchDesigner for audio-reactivity.

However, no amount of fancy projection-mapping-banjo tech is going to stand up on its own; it needs a song. Since I am a hobbyist singer-songwriter, I wanted to tie in that skill for this final sprint, and combine the two projects into one. Thus, I decided to write a song about my own songwriting process. After all, songwriting is basically music + word design, so the design process is already baked in. Also, it's been a while since I wrote a song, so I wanted to try flexing the muscle again / shake off some of the rust.

The result is "12:09 am", shown above.

## 🎵About the Song

The song takes place over one night in my room, from just past midnight (hence "12:09 am"). I'm trying to write, but perfectionism keeps every word stuck in my head, because if it never comes out, it can't be wrong. The verses walk through the design process from empathize to assess. The two choruses share a melody, but I hum the first one with my mouth shut so I don't wake my roommates, and sing the second one out loud once the sun's up and I've stopped caring whether it's perfect. The "am" is in the title because an analog clock at 12:09 can't tell you which one it is.

### 📃Annotated Lyrics

**[Annotated lyrics, line by line →](lyrics/)**

## 🛠️The Process

So right off the bat, part of the challenge was the subject matter. The song was several layers of meta: it's a song → about songwriting, which → is a design process for music and words, but also → is a specific songwriting story to highlight how that process went for THIS SONG. It's an ouroboros!

### ✍️Writing It

Songwriting is basically designing music for myself, so I'm the user, and the empathy step was mostly me being honest about why I haven't been writing. On 11/28 I wrote it out by hand. Perfectionism and self-confidence keep the words in my head, and I end up with empty notebooks and a lot of procrastination. Or, as I put it at one point, "I can't fuck up if I don't start." So my How Might I became "how might I fill the notebook before it's perfect?"

My first draft was a big, ambitious moon-landing metaphor, and it flopped. I killed the project for a bit to rethink it, but the failed draft ended up as Verse 3 ("Built a moon last night / Never got it off the ground").

Before rebuilding, I went back through my older songs, the ones I'd actually call finished, to figure out what my writing voice is. Most of them have one big nature or sky metaphor and a lot of rhyme, and the best ones have a blunt, conversational line that cuts through the imagery. My biggest weak spot is that my first lines are usually better than what I revise them into. I keep swapping them out for something prettier and vaguer. So I gave myself a few rules for the rebuild:

- One world: my room, one night, from just past midnight to dawn.
- Show the time, never state it. The title is the only place "12:09 am" shows up.
- Plain words in the chorus.
- Keep the first weird version of a line.

For testing, I set up four AI critics as subagents and ran every round of revisions past the same four. None of them knew anything about the song or the assignment beyond the lyrics in front of them. The four were a hard-to-impress music journalist from an indie publication, a regular person at an open mic who likes music but doesn't play, a demanding lyric-craft teacher, and a touring indie-folk songwriter with taste like Death Cab for Cutie, Hozier, Phoebe Bridgers and Gregory Alan Isakov. Most of them went through the lyrics line by line; the open-mic listener just gave gut reactions, like they were telling a friend after the show.

"Hung up" (as in hanging up the LED lights) kept reading to them as a phone call, so it became "plugged in." All four flagged an archaeology-themed version of Verse 2, too, so I rewrote it around the word maps on my desk. They also had notes on performing it, like palm-muting the banjo in the first chorus so the jump to loud in the last one lands, and leaving a beat of silence before "fuck it."

### 🎼The Music

I wrote it on banjo because it's my primary instrument at this point, and because the Creative Code side of the project projection-maps onto it, so the banjo is also the screen. It's in Double C tuning dropped a half step (f# B F# B C#), in B minor, at 104 BPM.

The verse is a walkdown, the kind you hear in Summer Skin (Death Cab for Cutie), What We Left Behind (Hydromag) and Champagne Supernova (Oasis). The open 4th string holds a B underneath while one finger walks down the 3rd string, a fret at a time. The chorus lifts into a 4-bar loop in F#, and the interludes before each chorus build up into it. For the overall arc I was thinking of songs that start quiet and end loud, like Transatlanticism (Death Cab for Cutie) and I Know the End (Phoebe Bridgers). The choruses do that on a smaller scale, going from a hum over a palm-muted banjo to full volume.

Ableton runs the backing tracks and the live effects on my banjo and vocal mics, and sends the audio over to TouchDesigner for the visuals. The whole arrangement is 97 bars, with a locator marking each section, plus a 2-bar click lead-in on a headphones-only track so I come in on time.

<details class="contraband" markdown="1">
  <summary>Chords and tuning</summary>
  <div class="body" markdown="1">

Frets are listed 4th-3rd-2nd-1st string. The 5th string is always open (an f# drone).

**Verse:** a B pedal on the open 4th string, with one finger walking down the 3rd string.

| Bar 1           | Bar 2               | Bar 3         | Bar 4         |
| --------------- | ------------------- | ------------- | ------------- |
| Bsus2 `0-0-0-0` | Bmaj7sus2 `0-4-0-0` | Bm7 `0-3-0-1` | Bm6 `0-2-0-1` |

Into the chorus, the 4-bar interlude after verses 2 and 4 ramps up instead of idling, ending on E `5-5-5-0` (one fret from the chorus's Emaj13, so it previews the chorus) and C#7sus4 `2-2-0-0`.

**Chorus:** a 4-bar loop in F#.

| Bar 1         | Bar 2            | Bar 3            | Bar 4                                |
| ------------- | ---------------- | ---------------- | ------------------------------------ |
| F#5 `7-7-7-0` | F#maj7 `7-7-6-0` | Emaj13 `5-5-4-0` | Dmaj13 `3-3-0-0` → C#7sus4 `2-2-0-0` |

C#7sus4 pulls back to F#5 on every loop. Out of the chorus: F#5 → Bsus2 `0-0-0-0`.

  </div>
</details>

### 🕰️The Visuals

<!-- TODO: screenshots or a capture of the TouchDesigner show -->

The visuals run on the TouchDesigner show system I started in [Week 10](../week-10-skills-growth-milestone/), and they're projected onto the banjo's head. An Orbbec depth camera tracks 7 dots on the banjo, and a shader draws the show onto the head wherever it is, so the head turns into a little round screen that moves with me.

The main image is a clock, since that's where the title comes from. The hands start at 12:09, drift toward 3 a.m. in Verse 3, spin through dawn, and land at 6:00 (fully apart) in the final chorus. Everything looks like it's drawn in pencil, down to the wobble and the paper grain. The lines only "boil" (get redrawn every few frames, like hand-drawn animation) where the lyrics are restless, and hold still everywhere else. The song opens and closes on a photo of the actual clock in my room, and everything in between happens on the pencil page.

The dial also holds everything in. For most of the song nothing goes past its edge, the same way "nothing's wrong if it stays inside."

- Intro and Verse 1: the photo of my clock fades up and turns purple (the LED light in my room), and stars switch on one by one behind it, like the plugged-in sky. Then a pencil sketch of the clock draws in over the photo, and loose arrows get scribbled in at random.
- Verse 2: a hand-drawn word map with no words in it, while faint scribbles fill the dial and blur as the verse goes on.
- Chorus 1: fire inside the dial that reacts to my humming but is capped. The dial bites in a little on each "hmm," and the picture dims on "Not out loud."
- Verse 3: the moon keeps trying to rise and sinks back down. Then the audio reactivity flips, so the louder I sing, the darker it gets, and it slowly zooms into a crater.
- Dawn: the hands spin forward, the purple shifts warm, the moon fades, and the stars switch off one by one.
- Verse 4: the night picture splits down the middle and slides off both edges like curtains, and warm sunlight fills the page. The word map and arrows from earlier come back as dark pencil marks, get crossed out with two big strokes, and stay there anyway.
- Final chorus: the page burns from the bottom up, and the fire rises out of it, following my voice.

Then it hard cuts back to the photo of the clock at 12:09, lit purple, and fades out.

A lot of this changed after run-throughs. My original plan had the hands start pressed together at 12:00 like praying hands and the dial break open in the final chorus; now they start at 12:09 and the page burns instead. I'd also been using the rings from a test pattern as the dial until I swapped in the photo of my clock. The banjo head is pretty small from a distance, so I made the pencil lines and arrows about 1.5× bolder. "Not out loud" also used to drop to near-black, which just looked like a glitch, so now it only dims to about half.

Cueing was its own problem, because I don't have 3 hands. The visuals follow Ableton's transport and locators, so they always know where we are in the song, and moving a locator re-times the show without touching any code. A 4-button foot pedal covers play/stop, restart from the top, a color cycle, and a big reverb toggle (the visuals glow along with the reverb). Ableton can't map the pedal's messages, so TouchDesigner reads the pedal and controls Ableton itself.

## 🎤The Performance

<!--
Outline (hidden on the live site):
- This is the Assess stage for the making process, the way Verse 4 is for the song.
- How 12/2 at Wild Provisions went. Did the hum-to-shout contrast land live?
- Anything that broke or surprised me with the visuals.
-->

## 💭Reflection

### 🎤On the Performance/Song

### 🏫On The Semester

<!--
Reflection outline (hidden on the live site):
- How it went: <after the performance>.
- Ties: friction worth keeping and the learning map that loops (Week 4, ../week-4-trust-the-process/#reflection); help only works if you want the skill back (Week 5, ../week-5-cognitive-reloading/#reflection).
- Making my own structure one last time (Weeks 2, 3, 10).
- Open question: "Do I care about writing songs? I don't really write them anymore." Did this answer it?
-->

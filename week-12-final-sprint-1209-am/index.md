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

The song takes place over one night in my room, from just past midnight (hence "12:09 am"). I'm trying to write, but perfectionism keeps every word stuck in my head, because if it never comes out, it can't be wrong. The verses walk through the design process, from empathize to assess, and the two choruses share one melody: first hummed with my mouth shut so I don't wake my roommates, then sung out loud once the sun's up and I've stopped caring whether it's perfect. The title comes from the clock on my wall: at 12:09, an analog clock can't tell you if it's am or pm, so the title has to.

### 📃Annotated Lyrics

**[Annotated lyrics, line by line →](lyrics/)**

## 🛠️The Process

So right off the bat, part of the challenge was the subject matter. The song was several layers of meta: it's a song → about songwriting, which → is a design process for music and words, but also → is a specific songwriting story to highlight how that process went for THIS SONG. It's an ouroboros!

### ✍️Writing It

<!--
Outline (hidden on the live site):
- The problem, in my own words (Notion, "My notes 11/28"): perfectionism and self-confidence keep the words inside, so the result is empty notebooks and procrastination. "I can't fuck up if I don't start."
- How might I fill the notebook before it's perfect?
- The moon-landing draft (11/28): big and ambitious, never got off the ground. "I killed the project for a bit. Need to re-think this." It ended up as Verse 3.
- The rebuild rule: one world (my room, one night), show the time but never state it, chorus in plain words.
- Studying my own voice from my older songs: my first lines are usually better, and revising makes them generic. Keep the first weird version.
- Blind critics: specific line fixes live in the annotations; the performance notes (palm-mute chorus 1, a beat of silence before "fuck it," commit to the ahhs) shaped how I play it.
-->

### 🎼The Music

<!--
Outline (hidden on the live site):
- Why banjo in double C (tuned down), and the verse walkdown references (Summer Skin, What We Left Behind, Champagne Supernova). What We Left Behind is also the lyric-meter model.
- The verse is a B pedal with one finger walking down the 3rd string; the chorus lifts to a loop in F#.
- How the arrangement was built in Ableton: the locators are the source of truth (97 bars, plus a 2-bar click lead-in on a headphones-only track).
-->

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

<!--
Outline (hidden on the live site):
- Built on the TouchDesigner show system from Week 10 (../week-10-skills-growth-milestone/).
- A clock face for the title: hands pressed together at 12, coming apart at 12:09, fully apart at 6:00 (dawn) in the final chorus.
- The look: everything drawn in pencil (double strokes, wobble, paper grain). Lines only "boil" where the lyrics are restless (V1b, V2, V3). A photo of my real clock bookends the song: the real room at the start and end, the pencil page in between.
- The dial is a container: everything stays inside the circle ("nothing's wrong if it stays inside") until the curtains split and light spills past the edge in Verse 4. In the final chorus the page burns and the fire rises free.
- Section by section: stars switch on (the plugged-in sky), a word map with no words (V2), the moon that won't rise (V3), stars switch off at dawn, V2's scribbles and V1's crossed-out arrows come back and stay (V4).
- The fire is audio-reactive: capped in Chorus 1, inverted in Verse 3 (the louder I sing, the darker it gets), and fully following my voice in the final chorus.
- Cueing: "I don't have 3 hands," so the visuals follow Ableton's transport and locators. A 4-button foot pedal (Chocolate Plus) handles play/stop, restart, color cycle + afterimage, and big reverb.
-->

## 🎤The Performance

<!--
Outline (hidden on the live site):
- This is the Assess stage for the making process, the way Verse 4 is for the song.
- How 12/2 at Wild Provisions went. Did the hum-to-shout contrast land live?
- Anything that broke or surprised me with the visuals.
-->

## 💭Reflection

<!--
Reflection outline (hidden on the live site):
- How it went: <after the performance>.
- Ties: friction worth keeping and the learning map that loops (Week 4, ../week-4-trust-the-process/#reflection); help only works if you want the skill back (Week 5, ../week-5-cognitive-reloading/#reflection).
- Making my own structure one last time (Weeks 2, 3, 10).
- Open question: "Do I care about writing songs? I don't really write them anymore." Did this answer it?
-->

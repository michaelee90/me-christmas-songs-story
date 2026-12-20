# Are All Christmas Songs Merry?

**Data Journalism · Scrollytelling · D3.js · Sentiment Analysis · Illustration**

**Read the story:** [michaelee90.github.io/me-christmas-songs-story](https://michaelee90.github.io/me-christmas-songs-story/)

A scrollable data story on the moods of 80 Christmas soul songs, written for the Data Visualisation Society (DVS) mentorship programme. Using Spotify's mood scores, VADER sentiment on song lyrics and Russell's Circumplex Model of Affect, the story asks whether festive songs are as cheerful as their jingling bells suggest.

Written by Michael Ee · Published on 20 Dec 2026

---

## Research Question

> *Beneath jingling bells and mistletoe, are we curling up to sadder songs every festive season than their Yuletide cheer lets on?*

A follow-up question looks at listener perception: *where Spotify calls a Christmas song sad, do listeners hear it as tender, warm or nostalgic?*

---

## Overview

Spotify scores every track for **valence** (how positive it sounds) and **energy** (how intense it feels). Plotting the two against each other, with a cut at 0.5 on each axis, places every song in one of four moods taken from Russell's Circumplex Model of Affect:

| Mood | Russell's term | Valence | Energy |
|---|---|---|---|
| Merry | excitement | high | high |
| Restless | distress | low | high |
| Blue | depression | low | low |
| Peaceful | contentment | high | low |

The 80 songs of the dataset's Christmas Soul playlist are compared against a yardstick of 5,058 other R&B tracks. The story then reads the lyrics, the voices and the decades behind the moods, and ends with a mood picker that recommends a song and draws a shareable Christmas card.

---

## Key Findings

- Only **30%** of the 80 Christmas soul songs land in Merry, against **46%** of R&B songs
- **29%** of the Christmas songs are Blue, against **19%** of R&B songs; Nat King Cole's The Christmas Song (1961) sits near the bottom left, with an energy score of just 0.07
- **43 of the 80** songs sit close to a dividing line, so a small change in score could tip them into a neighbouring mood
- The lyrics of Blue and Merry songs score almost alike in sentiment (VADER: **0.18** vs **0.21**), sharing positive words such as "merry", "bright", "happy", "love" and "heart"
- Male singers sang Blue more often (**11 of 31** songs) than female singers (**8 of 34**), while **3 of 7** mixed-voice duets were Blue
- The **18** Restless songs sit near the middle of the scatter (valence 0.24 to 0.50, energy 0.50 to 0.92), reading less as distressed and more as lively songs with a wistful edge
- Nostalgia, a mixed emotion, is hard to place on Russell's model, which treats pleasure and displeasure as strict opposites

---

## Methods & Tools

| Step | Approach |
|---|---|
| Data | TidyTuesday Spotify Songs dataset (21 Jan 2020): 32,833 rows, 28,356 unique tracks; Christmas Soul playlist (80 songs) vs all other R&B tracks (5,058) |
| Mood mapping | Valence and energy cut at 0.5 into four quadrants, labelled after Russell's Circumplex Model of Affect |
| Lyrics | Lyrics for 73 of the 80 songs from LRCLIB, scored line by line with VADER and averaged per song |
| Voices and eras | Solo or group, and men, women or mixed voices, checked for 72 of the 80 artists; recording years checked and corrected where the dataset listed a later compilation |
| Visualisation | D3.js scatter over an R&B density grid, decade timeline, voice cards, lyric bar chart, word clouds shaped as a bauble and a tree, and a mood picker with a share card drawn in the browser |
| Story and art | Scroll-driven steps over full-screen illustrations, drawn first with pencil and paper and enhanced using Google Flow |
| Audio | Spotify embed player for song samples |

**Libraries and tools:** `D3.js v7`, HTML, CSS, JavaScript, Python (`pandas`, `vaderSentiment`), Spotify iFrame API, Google Flow, Claude Code in Visual Studio Code

---

## Repository Structure

```
me-christmas-songs-story/
├── index.html      # the full story: text, styles, data and D3 code in one file
├── ill/            # original illustrations (scene art, singers, pudding, elves)
└── README.md
```

The page runs as a static site on GitHub Pages, with no build step. To view it locally, serve the folder with any local web server:

```bash
git clone https://github.com/michaelee90/me-christmas-songs-story.git
cd me-christmas-songs-story
python -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Sources

1. Spotify for Developers, "Get track's audio features" (valence and energy definitions)
2. Russell, J. A. (1980). A circumplex model of affect. *Journal of Personality and Social Psychology*, 39(6), 1161–1178.
3. TidyTuesday, Spotify Songs, 21 January 2020, collected with the spotifyr package (Thompson, Parry, Phipps and Wolff)
4. Sachs, M. E., Damasio, A. and Habibi, A. (2015). The pleasures of sad music: a systematic review. *Frontiers in Human Neuroscience*, 9, 404.
5. Barrett, F. S. et al. (2010). Music-evoked nostalgia: affect, memory, and personality. *Emotion*, 10(3), 390–403.
6. Hutto, C. J. and Gilbert, E. (2014). VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text. *ICWSM*, 8(1).
7. LRCLIB, an open lyrics database

---

## Credits

Many thanks to Sirui Zhu, Data Visualisation Society Mentor, for her guidance over the 10-week mentorship, and to the Data Visualisation Society for the mentorship programme. Thanks also to TidyTuesday for the dataset.

All illustrations are original. No album artwork or published sheet music is used.

---

## About Mike

Hi there! I'm a creative learning and development professional branching into data science and analytics. My background in graphic design, education and civil service shapes how I approach problem-solving: making data-derived actionable insights clear for public good.

- Portfolio: [mikeee.co](https://www.mikeee.co)
- Data science portfolio: [michaelee90/data-science-portfolio](https://github.com/michaelee90/data-science-portfolio)
- GitHub: [@michaelee90](https://github.com/michaelee90)

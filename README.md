# Offline AI Reading Coach for Ghana

**Status: early prototype. A browser demo (`index.html`) lets you read a passage aloud and get word-level accuracy and words-correct-per-minute, using a small open speech model that runs on your device. It has not yet been tested with learners. The offline Android app described below is still to be built, here in the open.**

**Try the demo:** https://YOUR-GITHUB-USERNAME.github.io/offline-reading-coach/

A small speech model that runs on a low-cost Android phone with no internet. It listens to a learner read aloud, estimates their reading level and gives them practice at that level. Children's voice data stays on the device or with the school.

Led by Kafui Adjaho, Executive Director of [YEdTech Foundation](https://yedtechfoundation.org), a licensed Ghanaian nonprofit working on educational and digital inclusion.

## The problem

Many senior high school students in Ghana cannot yet read at the level their courses assume. Teachers have few ways to measure each student's reading level often, and most AI reading tools need steady data bundles, a cloud account and the sending of children's voices to servers abroad.

## Our approach: Foundations First

- **Reading level, not exam coverage.** The coach aims at the reading level each learner has now.
- **Follows Ghana's own sequence.** Practice follows the government's Intervention English sequence for senior high schools.
- **Measured from day one.** Learners are measured from the start, and results will be published whether they are good or bad.
- **Small and offline.** It uses an open speech model small enough to run on an inexpensive phone, so it doesn't depend on a frontier model API.
- **Community-held data.** Recordings are collected only with consent, kept locally, and their use is governed with schools and parents.

## What already exists

- A working browser prototype: three graded sample passages, on-device transcription with the open Whisper tiny English model (via Transformers.js), and word-by-word scoring that shows correct and missed words, accuracy and words correct per minute. Audio is processed in the browser and never uploaded.
- 71 Senior High School English Language video scripts, aligned to Ghana's GES/NaCCA curriculum (YEdTech Foundation)
- An established nonprofit with a national NPO licence and curriculum production capacity

## Plan (12 months)

| Quarter | Milestone |
|---|---|
| Q1 | Collect consented recordings of Ghanaian learners reading aloud; test open small speech models on Ghanaian-accented English |
| Q2 | First working Android build that scores a read-aloud passage offline |
| Q3 | Pilot with learners in partner schools, led by trained teachers |
| Q4 | Publish pilot results, code and model weights openly |

## Openness

Code, documentation and non-personal results will be released under open licences. Learners' voice recordings will not be published.

## Contact

partners@yedtechfoundation.org

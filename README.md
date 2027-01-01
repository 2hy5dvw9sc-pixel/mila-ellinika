# Mila Ellinika

A Greek speaking practice app in a single HTML file. Say a phrase, get a mark out of 10, and see which words were missed.

## Features

- Two modes with their own links: `#read` (words and phrases to read and hear, no microphone or download) and `#speak` (marked pronunciation)
- "I know this" in Read, which switches on a building's lights. Kept apart from speaking marks
- A Greek village: tap a building to choose a level, and its lights come on as you master phrases
- 120 phrases across five CEFR levels, A1 to C1
- A Latin-letter guide under each phrase, and a Greek alphabet to tap and hear
- Speech marking, word by word and by sound, with sound tips
- Playback and a melody check (pitch, speed, pauses)
- 30 situations to answer in your own words, with example answers
- Word of the day, level checks and a daily streak
- A box for typing or keyboard dictation when the microphone is blocked

## Run it

Serve the folder and open it in Chrome, Edge or Safari:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000. The microphone needs `localhost` or an `https` address. Any static host works, including GitHub Pages.

## Good to know

- Speech recognition is the browser's own service, which may send audio to the browser's maker. Recordings stay in the page.
- **On-device listening** (Settings; always on for iPhone and iPad, because Safari's own speech recognition can stop hearing): records you, then runs Whisper base (8-bit, via transformers.js) in the browser. About 90 MB from jsDelivr and Hugging Face, cached after the first load. No audio is uploaded. "Best" uses Whisper small, about 260 MB.
  - **Experimental for Greek.** The method comes from Spreek Nederlands, where the cut-offs were measured on Dutch speakers. Here they are guesses, set more leniently, and have not been tested on Greek recordings. The cut-offs are in `fitGrade`, and the language check is in `check` inside `WORKER`.
- At start-up the page checks the server for a newer version and loads it. **Change the `app-version` meta tag with every release**, or open copies won't update.
- Progress is saved in the browser only.
- Written feedback on situations works only when the page runs inside Claude. Elsewhere you compare with the example answer.
- Marks are a practice guide, not an assessment. Phrases and pass marks are not official exam material. The Greek has not been checked by a native speaker.

## Editing

Phrases are in `DATA`, situations in `SIT` and words in `WORDS`, all in `index.html`. Progress is saved by position, so don't reorder or insert phrases or situations. The buildings are drawn for 24 phrases per level.

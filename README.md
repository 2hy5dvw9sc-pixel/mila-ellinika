# Mila Ellinika

A Greek speaking practice app in a single HTML file. Say a phrase, get a mark out of 10, and see which words were missed.

## Features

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
- On iPhone, Safari's speech recognition can stop hearing. This version has no on-device listening, so use the keyboard box if that happens.
- Progress is saved in the browser only.
- Written feedback on situations works only when the page runs inside Claude. Elsewhere you compare with the example answer.
- Marks are a practice guide, not an assessment. Phrases and pass marks are not official exam material. The Greek has not been checked by a native speaker.

## Editing

Phrases are in `DATA`, situations in `SIT` and words in `WORDS`, all in `index.html`. Progress is saved by position, so don't reorder or insert phrases or situations. The buildings are drawn for 24 phrases per level.

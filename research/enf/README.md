<p align="center">
  <img src="mark.svg" alt="monas" width="56" height="46">
</p>

<h1 align="center">The hum as a clock</h1>

<p align="center">
  <b>When was this recorded? The mains hum knows, to about a second.</b><br>
  <sub>Anything recorded near a socket carries the grid's frequency, and the grid never sits still.</sub>
</p>

## The idea

The European grid runs at 50 Hz, but never exactly. The frequency wanders by
a few hundredths of a hertz all day, the same way everywhere on the
continent, and Fraunhofer ISE in Freiburg logs it once a second.

A microphone near anything plugged in hears that wander as a hum. Slide the
hum along the grid's log until the two move together, and you know when the
recording was made. Forensic labs use this to check whether a recording is
what it claims to be. This page does it in a browser, step by step and in
front of you. Your files never leave your computer.

## Start it

You need Python 3:

```sh
cd research/enf
python3 -I server.py
```

Then open <http://127.0.0.1:7380/>. The server fetches the grid's log from
Energy-Charts for the days you ask for, and sends them nothing else. You can
also open `index.html` directly, but then you have to bring the log yourself.

## Try the demo

Press **Try the demo**, or open <http://127.0.0.1:7380/?demo>. It makes up
five minutes of a humming room, hides it in a real hour of the Freiburg log,
and finds it again, 0.07 s from where it was hidden.

## Your own recording

1. **Record five to ten minutes** near something that hums: a charger, a
   transformer, a fluorescent tube, a cheap LED lamp. A phone video is fine.
   Avoid motors, such as a fridge: they hum slightly off the grid's
   frequency, and the page ignores that.
2. **Drop the file on the page.** If its name or container holds a date, the
   page fetches that day of the log itself. If not, pick the day (UTC) and
   press **Fetch from Energy-Charts**.
3. **Choose how wide to search**, if you don't trust the file's date:

   | Option | Searches | Takes |
   |---|---|---|
   | that day | one day | a second |
   | the week around it | 3 days either side | a few seconds |
   | the month around it | 15 days either side | about 15 s, and a minute or two to fetch the first time |

   **near the file's own time** narrows the search to two minutes either side
   of what the file claims.
4. **Read the answer.** You get the start time, its ± and the fit, next to the
   file's own time. If the recording fails one of the checks, the page says
   which one and gives no time.

## Good to know

- **Length matters.** Under 170 seconds of usable hum the page shows only its
  best guess: a short stretch of grid looks like too many others.
- **The time is when the sound starts**, on the log's clock. The ± covers the
  noise in your recording, not the camera's own delay.
- **File names lie.** The test phone names its videos seconds before the
  first frame it keeps.
- **One grid at a time.** The Freiburg log covers continental Europe.
  Britain, Ireland, the Nordics and the Baltics have grids of their own, so
  drop their log on the page as JSON or as a CSV of `unix_s,frequency_hz`.
  The page can tell 50 Hz from 60 Hz, but not one 50 Hz grid from another.

## The film

Once there is an answer, **Play the film** shows the whole story in one
moving picture, sized for a phone feed (1080×1350). First the question,
then the video. Then the hum slides along the grid's log until it fits, and
the start time appears in large amber figures. Last, the video plays with
the grid's time on every frame.

| Key | |
|---|---|
| Space | pause |
| ← → | skip |
| R | start again |
| M | sound on or off |
| F | full screen |
| X | record about 20 seconds as a video |
| Esc | back to the page |

## On the command line

`enf_trace` (in the `monas` crate) turns a WAV into a trace, `match.py` finds
the trace in a log, and `optical.py` reads one from a flickering light on
video. The page's search is a port of `match.py`, and a test keeps them in
step. How it works, the rules and the measurements are in
[METHOD.md](METHOD.md).

## In this folder

| File | |
|---|---|
| `index.html`, `server.py` | The page, and the server that serves it and fetches the log |
| `METHOD.md` | How it works, why the rules are what they are, the command-line recipe |
| `match.py`, `optical.py` | Find a trace in a log; get a trace from video flicker |
| `fixtures.py`, `video_fixture.py` | Make test recordings with a known start |
| `test/` | `node test/static.mjs`, `node test/engine.mjs`, `node test/server.mjs`; Python tests: `python3 -B -m unittest discover -s research/enf` from the repository root |

The demo's hour of grid was measured by Fraunhofer ISE in Freiburg on
9 November 2026, 19:00–20:00 UTC, from Energy-Charts.info, under CC BY 4.0.

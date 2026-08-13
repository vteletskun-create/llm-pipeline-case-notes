# LLM pipeline — case notes

Three engineering decisions from a desktop system I designed, built and operate
on my own: it ingests long-form video, finds the segments worth cutting, renders
them as vertical clips and tracks how they perform.

The stack is local by design — yt-dlp, faster-whisper and FFmpeg run on the
machine, and the only paid call is to the Claude API for selection and copy.
That constraint is what makes the first note interesting: when compute is your
own, the scarce resource is time, and the ordering of work becomes the design.

These are write-ups, not a repository dump. The product logic and the
operational side are not published; what is here is the engineering.

| # | Case | What it is really about |
|---|------|-------------------------|
| [01](01-cost-by-signal-ordering.md) | Four hours of audio, ten minutes of transcription | Ordering work by cost, not by pipeline sequence |
| [02](02-truncated-model-output.md) | The model stopped mid-sentence and took the whole batch with it | Partial results from a structured response |
| [03](03-testing-a-platform-hypothesis.md) | Blaming the wrong layer | Isolating a variable instead of retreating from it |

## Context

- Electron + Node.js on the desktop, SQLite for state (12 tables)
- Python for the audio path: peak detection and faster-whisper transcription
- FFmpeg with NVENC hardware encoding for the render queue
- Claude API for segment selection, hooks and per-platform copy
- Runs unattended on a schedule: source reconnaissance every 30 minutes,
  automatic metric collection, daily database backups

## Why these three

Each one is a place where the obvious implementation works and is wrong. The
first is wrong about cost, the second about failure, the third about which layer
to blame. None of them announced itself — the first two looked fine until the
numbers were examined, and the third was actively misdiagnosed before it was
tested.

---

Viktor Teletskun · Tallinn · v.teletskun@gmail.com

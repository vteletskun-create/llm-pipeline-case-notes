# 01 — Four hours of audio, ten minutes of transcription

**The short version:** the obvious pipeline transcribes the whole file and then
looks for interesting parts. That spends the most expensive step on material
that will be discarded. Reversing it — cheap signals first, to decide where the
expensive step runs — cut transcription work by roughly an order of magnitude
without changing what the system finds.

## Context

A four-hour stream contains perhaps six moments worth cutting. To find them the
system needs to know what was said and when, which means word-level
transcription. Whisper on a local GPU is the slowest stage in the pipeline by a
wide margin — everything else is I/O or a single API call.

## The obvious version, and why it is wasteful

```
download → transcribe everything → ask the model which parts are good → render
```

This is correct and it is what most tooling does. It also spends its entire
compute budget before it knows anything. Ninety-five percent of a stream is
setup, dead air and conversation that goes nowhere; all of it gets the same
expensive treatment as the six minutes that matter.

The cost is not money — the machine is mine — but it sets the metric that
actually matters: hours from a video appearing to a finished clip. A moment
older than a day or two is nearly worthless, so wall-clock time *is* the
product.

## The version that is right: sort the work by cost

Three signals, ordered cheapest first, each one narrowing what the next has to
look at.

**Free — the platform already knows.** YouTube ships a "most replayed" curve in
its metadata, and `yt-dlp` returns it in the same call that fetches the title
and duration. It costs nothing extra and it is a record of where real viewers
rewound.

```js
// heatmap — the "most replayed" curve: real re-watch peaks from viewers.
// Arrives free in the same metadata; absent on fresh uploads.
return {
  id: j.id,
  title: j.title || j.id,
  duration: j.duration || null,
  heatmap: Array.isArray(j.heatmap) ? j.heatmap : null
};
```

The comment records the catch: fresh uploads have no curve yet. The signal is
strongest exactly where it is least available — on material everyone else has
already mined. It is a bonus, never a dependency.

**Cheap — the audio itself.** Peak detection over the waveform finds laughter,
shouting, sudden loudness and the pauses that precede a punchline. It reads the
audio once and returns candidate windows in the time it takes to decode:

```js
async function findWindows(materialId, wav) {
  setProgress(materialId, "peaks", "finding live windows");
  const out = await run(PY(), [path.join(__dirname, "py", "audio_peaks.py"), wav]);
  return JSON.parse(out); // {duration, windows:[[a,b],...]}
}
```

**Expensive — transcription, but only where the cheap signals pointed.** The
windows are passed straight through to the transcriber, which never sees the
rest of the file:

```js
if (windows?.length) {
  args.push("--windows", windows.map(([a, b]) => `${a}-${b}`).join(","));
}
```

The windows are stored on the material row (`window_start_sec`,
`window_end_sec`, `heatmap_json`), so a re-run does not recompute them and a
segment can be re-cut later by fetching only the piece of source it needs.

## What it costs you

This is a trade, not a free win, and the trade is **recall**. A quiet moment —
a good line delivered flatly, with no laughter and no rewind spike — produces no
cheap signal and never reaches the transcriber. Full transcription would have
caught it.

That is acceptable here because the same quietness that hides it from the
detector also predicts it will not travel as a short. The bet is that the cheap
signals correlate with the outcome, not merely with the content. For podcasts,
where there is no chat and audio is uniformly level, the bet is weaker and the
fallback is different: a fast, rough pass over the whole file, then the accurate
model only on what that pass flags.

Worth being explicit that this is a bet. It would be dishonest to present a
recall trade as pure optimisation.

## What I take from it

- The order of a pipeline is usually inherited from how you'd explain it to
  someone. That order optimises for narrative, not for cost.
- Before spending the expensive step, ask what cheap thing could tell you where
  *not* to spend it. Cheap signals do not have to be accurate — they have to be
  cheap and better than random.
- Signals the platform already computed and hands you for free are worth
  checking for before building your own. But treat them as a bonus: the ones
  that are free are usually free because they arrive late.
- Every filter that saves work also loses recall. If you cannot say what class
  of thing your filter misses, you have not understood it yet.

# 02 — The model stopped mid-sentence and took the whole batch with it

**The short version:** the selection step asks for a JSON array of candidate
segments. Occasionally the response hits the token ceiling and stops in the
middle of an object. `JSON.parse` throws, and a stage that had produced nine
perfectly good candidates returns nothing. The fix is to treat a truncated
structured response as a partial result rather than a failure.

## Context

After transcription, the transcript goes to Claude with an instruction to return
candidate segments — boundaries, a hook, a score and the reasoning for each.
The reply is a JSON array, and each element is substantial, because the
explanation is the part that makes the selection reviewable rather than
mysterious.

```js
const body = {
  model,
  max_tokens: 16000,
  system: (campHint ? `${sys}\n\n${campHint}` : sys) + learned,
  messages: [{ role: "user", content: /* transcript + instructions */ }]
};
```

## Symptom

On long transcripts, the whole stage would fail with a parse error. Nothing
reached the review screen, and the only way forward was to re-run the entire
selection — another full-length API call, another wait, and no guarantee the
second attempt lands under the ceiling either.

The failure was not random. It clustered on exactly the material that was most
expensive to reach this point: the longest sources, with the most candidates
worth returning.

## Root cause

`max_tokens` is a hard stop, not a hint. When the model reaches it mid-object,
the response is exactly what was generated up to that instant:

```json
[
  { "start": 412, "end": 447, "hook": "...", "score": 8, "why": "..." },
  { "start": 903, "end": 938, "hook": "...", "score": 7, "why": "..." },
  { "start": 1250, "end": 1290, "hook": "...", "sco
```

Nine complete objects and one fragment. `JSON.parse` is all-or-nothing, so the
nine went in the bin with the fragment. Raising `max_tokens` moves the boundary;
it does not remove it, and there is always a transcript long enough.

## Fix

Parse normally; if that fails, cut back to the last structurally complete object
and close the array by hand.

```js
const start = text.indexOf("[");
if (start < 0) throw new Error("no candidate array in response");

const body = text.slice(start);
try { return JSON.parse(body); } catch {}

// Truncated. Rewind to the last complete object and close the array.
const lastComplete = body.lastIndexOf("}");
if (lastComplete < 0) throw new Error("response cut off, no candidates survived");

try {
  const rescued = JSON.parse(body.slice(0, lastComplete + 1) + "]");
  db.log("selection", `model output was truncated — candidates rescued: ${rescued.length}`);
  return rescued;
} catch {
  throw new Error("model output truncated and unrecoverable — try re-running selection");
}
```

Three decisions in that block worth naming:

**It slices from the first `[`, not from position zero.** Models preface arrays
with prose more often than anyone would like. Anchoring on the opening bracket
removes a whole class of parse failure that has nothing to do with truncation.

**The rescue is logged, not silent.** A run that returned nine candidates
instead of twelve looks completely normal on screen. Without the log line there
is no way to tell a naturally short list from a truncated one, and no way to
notice that truncation has become frequent enough to need a real fix — smaller
batches, or a more compact schema.

**It still throws when nothing survives.** A rescue path that always returns
something is worse than a failure, because it hides the case where the response
was garbage from the first character.

## What I take from it

- `JSON.parse` is all-or-nothing, but a truncated array is not all-or-nothing
  data. Nine out of twelve results is a fine outcome; zero out of twelve is not,
  and the difference is four lines of code.
- Token limits are not an error condition — they are an operating condition on
  any generative call whose output length depends on input length. Handle them
  where you would handle a short read, not where you would handle a bug.
- Every silent recovery needs a log line. Recovery that leaves no trace turns
  into a wrong number nobody questions, which is a worse failure than the crash
  it replaced.
- Keep a hard failure for the genuinely unusable case. A parser that never fails
  teaches you nothing about your inputs.

# 03 — Blaming the wrong layer

**The short version:** clips started getting flagged as unoriginal content.
The obvious suspect was the render preset, and abandoning it would have cost the
best-looking output format. Testing the variable properly showed the preset was
innocent — the trigger was a category of *source segment*, which is a much
cheaper thing to avoid.

## Context

Source video is 16:9 and the target is 9:16, so something has to give. Two
presets, chosen per source:

- **crop** — cut to a 9:16 window around the speaker. Fills the frame, discards
  the sides.
- **fit** — the full width, scaled down, over a blurred background. Keeps
  everything, which matters when the source has graphics, captions or split
  screens that the crop would cut through.

Produced shows carry a lot of on-screen graphics, so fit is the right preset for
them. Fit is also the one that keeps the original frame visible inside the new
one — and that is what made it the suspect.

## Symptom

A run of uploads was flagged by the platform's unoriginal-content detector.
Fit-preset clips were among them. The natural reading: the detector recognises a
letterboxed 16:9 frame as reposted material, so fit is unusable and everything
must be cropped.

That conclusion is expensive. Cropping a show with lower-thirds and split
screens cuts through the graphics, and for some sources it makes the clip
unusable.

## What was actually tested

Rather than retreat from the preset, the two variables — **preset** and **which
segment of the source** — were separated and tested one at a time.

The flagged clips had something in common that had nothing to do with rendering:
they were built from **intro montages**. A show's opening is full-frame titles,
a logo animation and a music bed. Cut out and posted on its own, that is not a
clip of a conversation — it is somebody else's trailer, re-uploaded. Any
detector worth the name should flag it, and it would flag it just as hard at
9:16.

Conversational segments rendered with the same fit preset were then put through
the same checks. **Eight out of eight passed**, on two platforms.

## Conclusion, and what changed

The detector responds to the **segment**, not to the preset. So the fix belongs
in selection, not in rendering:

- The instruction to avoid intro and title sequences went into the selection
  prompt — the model is told what an intro looks like and not to propose one.
- The preset choice stayed a property of the source: produced shows with dense
  graphics get fit, raw streams get crop.

One related detail from the same investigation, in the render code:

```js
// Watermark removal is only needed where the edges of the source land in frame
// (fit / banner). A 9:16 crop cuts the corner logo off by itself — skip the filter.
// delogo takes pixels only, so measure from the real frame size.
function delogoFilter(preset, file) {
  if (preset !== "fit" && preset !== "banner") return null;
  ...
}
```

Same principle in miniature: the filter is applied where the geometry actually
puts the logo in frame, not everywhere as insurance. Insurance filters cost
quality on every clip that never needed them.

## What I take from it

- When output gets rejected, the first suspect is usually the most visible
  recent change. Visibility is not evidence. The preset was the thing I had been
  working on, which is the only reason it was suspected first.
- The cost of a wrong diagnosis here was not a bug — it was permanently giving
  up the better rendering path for every source. Retreating from a capability is
  a decision worth the hour it takes to test properly.
- Eight for eight is a small sample. It is enough to overturn "fit is unusable",
  and not enough to prove "fit is always safe" — so the rule I wrote is the
  narrow one, about intros, not a broad claim about presets.
- Where a defensive filter is applied is itself a design decision. Applying it
  everywhere looks safe and quietly degrades the cases that never needed it.

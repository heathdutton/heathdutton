<picture>
  <img src="https://frenchcurve.app/media/og.jpg" alt="French Curve" width="100%">
</picture>

# Béziers & Kittens

My wife letters by hand, on paper and in Procreate. Vectorizing tools fail her in a few ways. Too many points. Too few. Or hours of tweaking after are required. To the point that she often would just vectorize by hand, a rather tedious task.

Graphic designers have rules for where points go. Most tracers ignore them.

So a while back I made a *better* vectorizer. It did the job ok, using the same principles a designer uses when placing curves. But as I watched her use it my mind flooded with more ideas. I knew it could be something more...

[French Curve](https://frenchcurve.app) is what came out months later. Photograph (or import) your lettering, get clean vectors, then refine them by hand. This is available today for free on iPad, iPhone and Mac.

Some of my favorite memories are from days I spent at [Stamp Idea Group](https://stampideas.com) (formerly LWT), making Flash animations with my knockoff Wacom. It was just such a pleasure to doodle away the day in vector-land. I wanted that kind of relaxed, cozy vibe here. Apparently I've had a wishlist for this app cooking in the back of my head for years.

## Where the points go

A type designer puts points on the top, bottom and sides of each curve, with handles dead level or dead upright. It's about minimalism.

The tracer started as the web vectorizer, in TypeScript. The Swift port had to match it on over 1k glyph runs before it took over, and went several more steps.

## The Detail brush

Most tracers give you one slider for the whole image. Smooth a shaky stem and the crisp serif next to it vanishes with it.

French Curve gives you a brush. Drop Detail smooths what you paint over. Add Detail puts a corner back... even one that got simplified away, or whose points you deleted. I haven't seen that anywhere else, but it feels pretty natural to me.

<img src="https://frenchcurve.app/media/detail-brush-wide.webp" alt="Café already smoothed with Drop Detail, au lait still covered in points" width="100%">

## Versions

Lettering, like logo design, demands iteration.

Usually that means duplicate layers, or a "Beautiful Mind" Illustrator file. French Curve keeps versions as you go (automatically if you want). Lay any version over the art like an onion skin and compare as you draw.

The Version Gallery keeps them all in one place to flip through. Handy for a client review. Any version exports as it was, and the `.fc` file keeps every version plus the full undo history.

<img src="https://frenchcurve.app/media/iterate-wide.webp" alt="The Version Gallery with a thumbs up on the second take of la courbe" width="100%">

## Apple Pencil Pro

A long way from that knockoff Wacom. It's the first decent vector app to make full use of Apple Pencil Pro (for those with a recent iPad Air, Pro or mini).

The brush follows pressure and tilt. Lean past ~50° and it lies down along the Pencil, like the side of a lead. And more:
- Roll the barrel and a broad nib turns with it, like a real calligraphy pen. The eraser turns too, a rectangle with one sharp corner (which I love).
- Squeeze for a palette at the tip with your tools, brushes, colors, etc.
- A haptic tick when a point snaps onto another, a shape comes square, or a letter settles back on its line.

## Type that stays type

You can set a word in any of your fonts. Kern a letter, lift it off the line, warp the word, run it along anything you draw, or push one letter into a new shape. It's still functionally text. You can still fix a typo after bending it into an arch, etc.

In most apps, reshaping a letter means converting to outlines, and the text is gone. Here every glyph is its own vector art from the start.

<img src="https://frenchcurve.app/media/type-wide.webp" alt="Boulangerie set along an arch, still editable" width="100%">

## Try it (unless you hate cats)

[frenchcurve.app](https://frenchcurve.app), or the [App Store](https://apps.apple.com/app/apple-store/id6833048682?pt=1412540&ct=github&mt=8). No account, no subscription, no watermarks, no export limits. There is an optional purchase called "Cuddly Features" to make your drawing experience more pleasant, but it won't hurt my feelings if you skip it.

---

[frenchcurve.app](https://frenchcurve.app) ・ [Back to Profile](https://github.com/heathdutton)

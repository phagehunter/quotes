# Quotes

A quote a day, hidden under a lawn of bacteria drawn in characters. Click or tap to add
phages; each one clears a plaque until enough of the quote shows through to read it.

Live at **curtishoffmann.com/quotes**

## How it works

- One page, no build step, no dependencies. Everything is in `index.html`.
- The quote changes with the visitor's local date. The order is a fixed shuffle, so
  everyone sees the same quote on the same day and every quote appears before any repeats.
- Sound is off by default. Turning it on gives a soft water-bubble note as cells burst.

## Numbers on screen

The readout follows what a plaque assay actually reports:

- **Plaques** counts only phages that land on the lawn, the way only some phages plate.
- **% cleared** is the visible lysis.
- **Plate time** runs at 20 plate-minutes per second of play, capped at 22 hours, so a
  normal session reads as the usual overnight incubation.

## Previews

- `?all` lists every quote, uncovered, for proofreading.
- `?q=7` shows one quote (1 to 29, in source order) under the lawn.

## Adding a quote

Copy an entry in the `QUOTES` array near the top of the script in `index.html`:

```js
{
  text: "The quote itself.",
  who: "Who said it",
  src: "Where it came from, 2026",     // kept for reference, not shown on the page
  url: "https://example.com",          // becomes the Source link
  excerpt: true,                       // set when the text is trimmed
  poem: true,                          // set to keep line breaks
},
```

Order in the array does not matter. Adding or removing entries reshuffles the daily
rotation, so the quote on a given date will change.

## Nav button

For the site header, beside the sound toggle:

```html
<a href="/quotes" aria-label="Daily quote">
  <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor"
       stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
    <path d="M12 2.7 15.8 4.9v4.4L12 11.5 8.2 9.3V4.9Z"/>
    <path d="M12 11.5v4.6"/>
    <path d="M8.7 16.1h6.6"/>
    <path d="M10.2 16.4 7.8 20.9M13.8 16.4l2.4 4.5"/>
  </svg>
</a>
```

The icon inherits the surrounding text color, so it picks up whatever the header already
uses. `phage.svg` is the same mark as a standalone file.

# Changelog

## [0.3.0]

Themes from [trp-themes](https://github.com/trunk-reporter/trp-themes) 1.0.0, pared to the
21 variables this page uses, with the default written into the page so it is styled before
(or without) the engine. `theme-local.js` beside `index.html` is yours to fill in and an
upgrade never touches it.

## [0.2.1]

Live audio on the client library's own terms: `LivePlayer`'s `output` beside its `context`,
the `gain` setter beside `setGain()`.

## [0.2.0]

Live listening. A **LISTEN** control in the title bar plays calls as they happen, one
`LivePlayer` per call, each talkgroup panned to its own spot so two channels talking
together stay apart. The mode (**channel**, **starred**, **scan**) and the volume are
remembered; listening starts only on a click or a typed `/listen`, never on reload. While it
is on the scanner's auto-play pauses so a call isn't heard twice. The port report's round
two: one talkgroup wanted, asked of the recorder for that one alone.

## [0.1.0]

The port. tr-engine's IRC page fed by the recorder's own API and the transcribe plugin:
talkgroups as channels, calls as messages with their transcripts, affiliated radios as the
nicklist. Made for Trunk Recorder Pro 0.2.11 (interface API 1).

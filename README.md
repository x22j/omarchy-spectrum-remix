# Spectrum Remix

A remix of [Spectrum](https://github.com/dragosol/omarchy-spectrum) by Dragos Robu (MIT).

<img src="preview.png" width="640" alt="The pinned Spectrum Remix card in a green theme: Now Playing with album art and previous / play-pause / next buttons above a 60-band analyzer split into lows, mids and highs">

<img src="spectrum2.png" width="640" alt="The same card on a full desktop in a blue theme, showing the bars re-tinted from the theme accent">

## Install

```bash
omarchy plugin add https://github.com/x22j/omarchy-spectrum-remix.git --enable
```

Shell plugins run unsandboxed with your user permissions, so review the
repository before enabling it. Add **Spectrum Remix** to the bar from the bar's
widget settings if it is not placed for you (it defaults to the center section).

- **Theme-matched bars**: every band is shaded from the current theme's accent
  colour (lows = accent, mids/highs blend toward the foreground), so it follows
  `omarchy theme set` live. Set `"colorMode": "palette"` in the widget's
  `shell.json` entry for the original warm/mid/cool palette picks.
- **Now Playing** in the hover card: album art, title, artist · album,
  progress, and previous / play-pause / next buttons. The buttons work straight
  from the hover preview. When the card is pinned, ← / space / → (or `[` `]`)
  do the same. It uses Omarchy's own media service, so it controls the same
  player as your media keys.

Everything else (click to pin, middle-click pauses the capture, IPC, etc.) works
as in the original, under the id `jstn.spectrum-remix`:

```bash
omarchy-shell jstn.spectrum-remix open | close | toggle | pause | resume | state
```

Pause state: `~/.config/omarchy/spectrum-remix.json`.
Control FIFO: `$XDG_RUNTIME_DIR/omarchy-spectrum-remix.ctl`.

## Requirements

PipeWire (`pw-record`), Python 3 and FFTW (`libfftw3f`), all already present on
Omarchy. The helper only reads a sink monitor passively; it never changes your
audio routing.

## Remove

```bash
omarchy plugin remove jstn.spectrum-remix
```

## Changelog

**1.0.2**: fixed the hover card opening only 1 px tall on Omarchy 4.5. In 4.5 the
bar's window covers the whole screen, so the card's height came out negative and
was clamped to 1 px. The card is now placed from the bar strip's thickness, the
same way the shell's own popups are. Thanks to @ivancorrea (#1).

**1.0.1**: fixed the analyzer showing noise instead of music. Without `--raw`,
`pw-record` writes stdout as a Sun AU file (a 24-byte header and big-endian
floats), and the helper read those bytes as native little-endian samples. Every
song looked like full-scale white noise: a steady rise of about 3 dB per octave,
with the highs pinned near 0 dBFS. The helper now runs `pw-record --raw`, and the
bands show the real spectrum (pink noise reads flat).

**1.0.0**: theme-tinted bars and Now Playing controls.

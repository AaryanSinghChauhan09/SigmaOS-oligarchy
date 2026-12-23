# fk-oligarchy

A Cloudflare Worker serving one static page for `oligarchy.fyi`: the OLIGARCHY
banner over a tagline that rotates through the pitch for SigmaOS's patronage
model — billionaire money in, free operating system out.

It opens in SigmaOS's tokyo-night, the theme sigmaos-site is painted in, and
clicking the banner cycles the other 21 themes SigmaOS ships. Type is
JetBrains Mono, and `public/fonts/` holds copies of the two
woff2s it ships. Self-hosted rather than pulled from Google Fonts, so a
swapped fallback never reflows the page.

## Deploying

```sh
npx wrangler deploy
```

Routes `oligarchy.fyi/*` and `*.oligarchy.fyi/*` are declared in
`wrangler.jsonc`. DNS is two proxied `A` records pointing at `192.0.2.1` — a
placeholder, since the Worker intercepts at the edge and no origin is ever
contacted.

Unmatched paths serve the same page rather than a 404, so mistyped deep links
still land on the joke.

## Colour schemes

`bin/build-themes` reads every theme in `/usr/share/sigmaos/themes` (pass
another path as an argument) and inlines the palettes into
`public/index.html`. Each theme's `colors.toml` maps onto the five colours the
page uses: `background`, `green` for the banner, `blue` for the tagline,
`bright_cyan` for the link and `bright_foreground` for its hover, plus `accent`
for the banner's own hover.

Nothing is adjusted for legibility — a theme is shown as it defines itself.
That means `rose-pine` and `flexoki-light` render their link below 3:1 against
their own backgrounds, and a few dark themes keep taglines around 4:1. Picking
friendlier slots would mean showing colours those themes don't actually use.

## Editing the copy

`logo.txt` and `taglines.txt` are the sources. Run `bin/build-logo` after
editing the banner; taglines are a plain array in `public/index.html`, edited
by hand.

The banner is vector rather than a `<pre>`, which is how sigmaos.org draws its
logo. At the type sizes a phone lands on — around 5px, since this banner is 100
columns to SIGMAOS's 81 — Chrome's per-glyph rounding walks the rows out of
column and the word turns to mush. `bin/build-logo` emits the same art as one
SVG path instead, using JetBrains Mono's own geometry (block glyphs fill the
full 0.6em advance and −0.3 to 1.02em vertically, half blocks split at 0.36em)
and sigmaos-site's 0.0425em of tracking. So it draws what the `<pre>` was meant
to look like, at any size, on any device.

Taglines are held to two lines. The box is a fixed `3em` and the measure a flat
`40ch` — the widest that still wraps the longest tagline into two — so the
rotation never moves anything on the page. A longer tagline than
"Your free operating system…" (76 characters) breaks that and needs the measure
rechecked.
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-oligarchy) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — Amiga demo screensaver component — plays packaged FS-UAE demo disks under /usr/share when selected in Appearance > Branding > Screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer

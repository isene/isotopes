# Changelog

## 0.2.0 (2026-12-02)

- `isotopes --find NUCLIDE` opens on a nuclide, as `/` does:
  `isotopes --find U-238`, `isotopes --find 14C`. The bare
  `isotopes U-238` still works. When nothing matches, it opens on U-238
  and says so. On the try page, `app.html?a=isotopes&q=14C` can do the
  same.
- `isotopes --png FILE [--find NUCLIDE] [--size 120x50]` writes the whole
  chart, as `z` shows it, to a PNG and exits, with no terminal. A white
  ring marks the nuclide and a white line follows its decay chain, so
  the picture still reads when it is shown small. `--size` is in
  character cells of 10 × 20 pixels: `--size 160x45` gives 1600 × 900.

The `uams_2020` theme self-hosts FiraGO. Each weight and style ships twice: the full file, and a smaller Latin subset that most pages download instead. This page covers how the two are declared, how to regenerate the subsets, and how to check the result.

Introduced by [#1740](https://github.com/UAMS-Web/uams-statamic/pull/1740) for [#1737](https://github.com/UAMS-Web/uams-statamic/issues/1737).

## The files

All font files live in [`resources/fonts/firago/`](https://github.com/UAMS-Web/uams-statamic/tree/main/resources/fonts/firago).

| File | Size | Covers |
| --- | --- | --- |
| `FiraGO-<Style>.woff2` | 249 KB to 266 KB | the whole font, about 2,519 code points |
| `FiraGO-<Style>-latin.woff2` | about 31 KB | 240 code points: the Latin range below |

`<Style>` is one of the twelve weights and styles the theme uses:
- `Thin`, `ExtraLight`, `Light`, `Medium`, `SemiBold` and `ExtraBold`;
- the `Italic` of each, such as `LightItalic`.

The Latin range is the one Google Fonts serves as `latin`:

```
U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA, U+02DC, U+0304, U+0308, U+0329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD
```

## How the stylesheet declares them

[`resources/scss/bootstrap/uams_2020/uams-supporting/fonts.scss`](https://github.com/UAMS-Web/uams-statamic/blob/main/resources/scss/bootstrap/uams_2020/uams-supporting/fonts.scss) has two `@font-face` rules per weight and style, in this order:

1. The full file, with no `unicode-range`.
2. The `-latin` subset, with `unicode-range: $firago-latin-range`.

When several faces share a family, weight and style, the browser checks the one declared **last** first. So:

- **Latin text:** a page of common Latin text downloads only the subset.
- **Other characters:** a character outside the range, such as Polish `Ł`, Greek or Georgian, makes the browser download the full file. The character still renders in FiraGO, not in the system font.
- **The `font-family` stack** in `variables.scss` is unchanged: `"FiraGO", sans-serif`.

**Keep the full face first.** If the subset is declared first, the full face, which covers every character, is checked first, and every page downloads the full file again.

**Preloads.** [`resources/views/layout.antlers.html`](https://github.com/UAMS-Web/uams-statamic/blob/main/resources/views/layout.antlers.html) and `resources/views/pdf/news_release.antlers.html` preload the `-latin` files of Light, Medium and ExtraBold through the `vite_asset` tag. A preload must name a file the first render uses. Preloading a full file downloads 250 KB that a Latin page never uses.

## Regenerating the subsets

Regenerate them when a full file is replaced, for example with a new FiraGO release, or when the range changes. The tool is fontTools' `pyftsubset`. `uvx` runs it without installing anything into the project; it needs [uv](https://docs.astral.sh/uv/). The subsets in the repository were made with fontTools 4.69.1.

From `resources/fonts/firago/`, in a POSIX shell such as Git Bash:

```bash
R="U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+0304,U+0308,U+0329,U+2000-206F,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD"
for f in FiraGO-*.woff2; do
  case $f in *-latin.woff2) continue;; esac
  uvx --from 'fonttools[woff]' pyftsubset "$f" \
    --unicodes="$R" --layout-features='*' \
    --name-IDs='*' --name-languages='*' --notdef-outline \
    --flavor=woff2 --output-file="${f%.woff2}-latin.woff2"
done
```

What the options do:

- `--layout-features='*'` keeps kerning, ligatures and every other OpenType feature. Without it the subset drops features the full file has, and text set in the subset spaces differently.
- `--name-IDs='*'` and `--name-languages='*'` keep every name record, including the copyright notice and the license reference.
- `--flavor=woff2` needs the `woff` extra, which brings `brotli`.

If the range changes, change it in three places: the `$firago-latin-range` variable, the comment at the top of `fonts.scss`, and the command above.

## Checking the result

1. **Subset contents.** Open each subset with fontTools and check four things:
   - its code points are a subset of its full file's;
   - it keeps `é`, `€` and `—`, and lacks `Ł`;
   - its name table still carries the family name, copyright and license records.
2. **The test.** Run `npx vitest run scripts/firago-subsets.test.mjs`. It checks three things:
   - each full face comes before its subset, with the same style and weight;
   - every declared file ships;
   - each preload names a declared `-latin` file.
3. **The build.** Run `npx vite build`, and confirm `public/build/manifest.json` lists all 24 files.
4. **In a browser.** Serve two pages that use the built stylesheet in FiraGO, one of plain Latin text and one with characters outside the range. In the Network panel, or with `performance.getEntriesByType('resource')`:
   - the Latin page downloads only the `-latin` file;
   - the other page also downloads the full file;
   - `document.fonts.check('300 16px FiraGO', 'Ł')` returns `true`.

## License

FiraGO is under the SIL Open Font License 1.1, in [`resources/fonts/firago/OFL.txt`](https://github.com/UAMS-Web/uams-statamic/blob/main/resources/fonts/firago/OFL.txt). The license allows modified versions, and a subset is one.

- **Name.** The copyright statement at the top of `OFL.txt` declares no Reserved Font Name, so the subsets keep the name FiraGO.
- **Covered files.** `OFL.txt` stays in the same directory and covers every file in it.
- **Credits.** The README and `LICENSE` credit the directory.
- **If a release changes this.** If a future FiraGO release declares a Reserved Font Name, the subsets have to be renamed before they ship.

## Deploying

The change reaches staging only when a person deploys it. Agents do not deploy, and the person who deploys records it on the ticket.

Source: [bBoxType/FiraGO](https://github.com/bBoxType/FiraGO).

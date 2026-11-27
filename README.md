# RGreekL ligature mapper

Converts Greek text into the key sequence the **RGreekL** font expects, and swaps in
the ligature glyphs that printers used from the Renaissance to the 19th century —
`καὶ` set as one glyph, `στ` as one glyph, and some three hundred others.

There are two front ends over one engine: a single-page browser tool and a
stdin/stdout filter.

## How the encoding works

RGreekL is a legacy symbol font. Its glyphs live at **Latin** code points, so the
encoded text is ordinary Latin-1 and Latin Extended characters that only read as
Greek once the font is applied to them. `καὶ` comes out as the single character
`U+01C9`; paste that anywhere without the font and you get `ǉ`.

Letters follow the font's Beta-code layout:

| key | letter | | key | mark |
|---|---|---|---|---|
| `j` | final sigma | | `)` | smooth breathing |
| `q` | theta | | `(` | rough breathing |
| `c` | xi | | `/` | acute |
| `x` | chi | | `\` | grave |
| `y` | psi | | `=` or `~` | circumflex |
| | | | `+` | diaeresis |

Capitals carry their marks *after* the letter. The ligature table holds **370
glyphs over 299 keys**, taken from the RGreekL chart (Latin Supplement, Extended-A
and Extended-B).

## The page

Open `index.html`. Paste Greek on the left, read the encoded text on the right,
copy it out at the bottom.

**Serve it over http rather than opening the file directly.** Chrome treats a font
on a `file://` page as cross-origin and refuses to load it, so the preview falls
back to plain keys. Firefox is fine either way.

```sh
python3 -m http.server      # then open http://localhost:8000
```

GitHub Pages works too, and is the least trouble.

The font panel says which font is in use. `rgreek.ttf` ships beside the page and
loads on its own; you can drop a different RGreekL file on the panel to override
it, and that one is remembered in the browser.

What the page gives you beyond the conversion:

- **Input as Unicode Greek or Beta code.**
- **A live preview** in the font, with ligatures highlighted. Click any letter or
  ligature to choose plain letters instead, or a different drawing, either for that
  one spot or everywhere.
- **"Reads as"** — the Greek the encoder understood, so you can check it took your
  accents the way you meant.
- **How ligatures are chosen** — how freely to use them, which kinds, and all the
  orthographic details (circumflex form, iota subscript, combined breathing+accent
  marks).
- **The full catalogue** of 299 keys, searchable, with every drawing of each key and
  a count of how often it appears in your text.
- **Copy** as plain text or as HTML with the font applied.

### Kinds of ligature

| kind | examples |
|---|---|
| whole words | `kai`, `tou=`, `ou)k`, `th\n`, `e)sti` |
| beginnings and endings | `a)po`, `peri`, `sun`, `e)pi`, `-on`, `-oj`, `-ouj` |
| letter groups | `st`, `sp`, `ll`, `gg`, `ai`, `ei`, `tai` |
| single-letter variants | alternate shapes for one letter — off by default |

The chart advises using ligatures sparingly; **Sparing** keeps whole-word forms
only, **Full** adds letter groups.

### Varying the drawing

53 of the 299 keys are drawn more than one way — 38 have two drawings, 12 have
three, 3 have four. **Vary the drawing at random** spreads them instead of always
taking the preferred block, which reads more like a hand-set page.

It is seeded, not random. The choice is a hash of (seed, key, position), so the
same text always comes out the same way and the preview always agrees with what
*Copy text* gives you — re-rendering on every keystroke cannot reshuffle it.
**Shuffle** moves to a new seed. Glyphs you pinned in the catalogue stay put, and
`U+00AD` is never picked, being a soft hyphen that disappears wherever you paste it.

## The command line

`rgreekl.py` is the same engine as a filter, with a `nix-shell` shebang, so it needs
nothing installed:

```sh
echo 'Ἐν ἀρχῇ ἦν ὁ λόγος' | ./rgreekl.py
./rgreekl.py --vary --seed 7 --stats < greek.txt > encoded.txt
```

| option | |
|---|---|
| `--beta` | read Beta code instead of Unicode Greek |
| `--amount {sparing,moderate,full}` | how freely to use ligatures |
| `--kinds LIST` | exactly these kinds, overriding `--amount` |
| `--circumflex {hat,tilde}` | which circumflex key to emit, `=` or `~` |
| `--other-circumflex`, `--no-other-circumflex` | also match ligatures drawn with the other form |
| `--set {A,B}` | preferred block where both draw the same key |
| `--iota {pre,sep}` | combined glyphs `# $ %`, or a separate `\|` mark |
| `--combined {circ,all,off}` | combined breathing+accent marks |
| `--combined-set {a,b}` | which combined-mark block, 192– or 208– |
| `--narrow-iota` | narrow breathing mark on iota |
| `--vary`, `--seed N` | vary the drawing of keys that have more than one |
| `--pin KEY=CODE` | always draw KEY with that code point (repeatable) |
| `--on KEY`, `--off KEY` | force a key on or off (repeatable) |
| `--reading` | print the Greek the encoder read, not the encoded text |
| `--html`, `--font-name` | wrap the output in a span that applies the font |
| `--stats` | a summary and any warnings, on stderr |

The defaults are the settings the page is normally used with: all kinds but
single-letter variants, tilde circumflex, the other circumflex form allowed,
Latin Extended-A preferred, combined iota glyphs, combined marks with circumflex
only from 192–197, no narrow iota, no varying. `--help` prints each one.

The page and the script are checked against each other across 20 option
combinations on three inputs, comparing both the encoded text and the reading:
byte-identical every time. `hash32` is reproduced bit for bit, so `--vary --seed N`
gives exactly the glyphs the page shows at that seed.

The whole of John — 89,434 characters — takes about 0.2 s.

## The NA28 text of John

`na28-john.js` holds the Greek text of the Gospel of John in full: 21 chapters,
878 verses, 15,635 words, 89,434 characters, one verse per line with a blank line
between chapters. The page opens with it in the input; the **Whole of John** button
puts it back.

It was extracted from a local SQLite database of the NA28 text with

```sql
select chapter, verse, position, text from words
where book = 500 order by chapter, verse, position
```

and cleaned of everything that is not Greek, because the font would draw it as
letters or marks: the apparatus sigla (`U+2E00`–`U+2E0C` substitution,
interpolation, transposition and omission markers, `°`, `¹²³`, `U+02F8`, a stray
`U+1FCF`) and the two editorial parentheses in 9:7, since this font maps `(` and
`)` to the breathing keys. The comma, the semicolon and the high dot `·` are kept.

Chapter 5 has 46 verses, not 47: NA28 omits 5:4. The source has no full stops at
all — 1,362 high dots, 749 commas, 171 semicolons, no `.`.

## Files

| | |
|---|---|
| `index.html` | the page — engine and UI, no dependencies |
| `rgreek.ttf` | the font, loaded by the page from this folder |
| `na28-john.js` | the NA28 Greek text of John |
| `rgreekl.py` | the engine as a stdin/stdout filter |

## Credits

The font is **Rgreekl2** by **Vernon E. Kooy PhD**, © 2008 — "a font to imitate
Greek with ligatures as printed from the Renaissance to the 19th century". It is
freeware: freely distributable but not modifiable, and not for commercial use.

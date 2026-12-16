# Bob the Angry Flower: cartoon text extraction

The `transcriptions` subdirectory holds the text of every Bob the Angry Flower cartoon linked from
<https://www.angryflower.com/archive.html>, one file per cartoon. Work done 15–16 December 2026.

## What was done

1. Fetched the archive page. It links to 1,665 cartoon pages: 1,663 numbered pages ([`1.html`](transcriptions/1.txt) to
   [`1690.html`](transcriptions/1690.txt), with some numbers missing) plus [`battle.html`](transcriptions/battle.txt) and [`follow.html`](transcriptions/follow.txt).
   Other links (shop pages, the GoComics link, `uh.jpg`, `sub0.mp3` and so on) were left out.
2. Downloaded every cartoon page. Each holds exactly one cartoon image, and all 1,665 images were
   downloaded with no failures.
3. There is no OCR software on this machine, so the text was read straight off the images by Claude
   agents working through the cartoons in 24 batches.
4. Wrote each cartoon's text to a file named after its page, with `.txt` in place of `.html`
   (`1.html` → [`1.txt`](transcriptions/1.txt), `battle.html` → [`battle.txt`](transcriptions/battle.txt)).
5. Checked that all 1,665 files exist and are non-empty, and that there are no extra files. Tidied the
   layout of 256 files so that every file uses the same panel format.

## File format

- All visible text: titles, captions, speech and thought balloons, sound effects, signs, labels and
  the signature/date.
- Panels are in reading order with a single blank line between them. Panels with no words are left out.
- One balloon or caption per line. A balloon that wraps over several lines is joined into one line.
- Spelling, punctuation and capitals are kept as lettered (mostly all-caps).
- No speaker names, descriptions of the art or commentary are added.

## Things to know before relying on the text

- **Uncertain readings.** Best guesses are marked `[?]` (about 560 files have at least one) and
  unreadable text is marked `[illegible]` (about 150 files). Most of these are the small handwritten
  signature and date. Others are titles, tiny print or dense lettering. For example, the title in [1465](transcriptions/1465.txt)
  is a guess, and the alien writing in [1324](transcriptions/1324.txt) and [1485](transcriptions/1485.txt) is marked `[illegible]`.
- **Song lyrics were not copied.** Where a cartoon quotes a real copyrighted song, the lyrics are
  replaced with a placeholder such as `[song lyrics: Lenka, "The Show"]`. This applies to [175](transcriptions/175.txt), [600](transcriptions/600.txt),
  [924](transcriptions/924.txt), [1022](transcriptions/1022.txt), [1224](transcriptions/1224.txt), [1238](transcriptions/1238.txt), [1351](transcriptions/1351.txt) and [1672](transcriptions/1672.txt). The four song names in [1672](transcriptions/1672.txt) were matched from memory and
  could be wrong. Parodies and original lyrics were transcribed normally. The cartoons were not all
  checked for lyrics after this rule was set, so an earlier file could still quote a song.
- **Reading order.** In strips with unusual layouts, such as [1690](transcriptions/1690.txt)'s diagonal panels, the order of the
  balloons is a best guess.
- **Logos.** Scrambled or stylised "Bob the Angry Flower" logos are written out as plain words.

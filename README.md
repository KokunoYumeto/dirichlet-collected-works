# G. Lejeune Dirichlet, collected works — original texts and English translation

Dirichlet's *Werke*, both volumes of the edition of the Berlin Academy: volume I (1889, edited by Leopold Kronecker) and volume II (1897, planned by Kronecker and completed by Lazarus Fuchs).
AI models transcribed the French, German and Latin texts from the scans and translated them into English.

**For the phone:** *Works, Volume I*: [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Dirichlet_Works_I_original_and_English.epub) (EPUB, 3.7 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Dirichlet_Works_I_English_to_listen_to.epub); *Works, Volume II*: [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Dirichlet_Works_II_original_and_English.epub) (EPUB, 1.0 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Dirichlet_Works_II_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

| Volume | Reader | LaTeX | Also on Hexagon |
| --- | --- | --- | --- |
| I (1889): the opening pages and Papers I–XXXVI, with Kronecker's notes | [PDF](volume-1/Dirichlet_Works_Volume_I_Original_and_English.pdf) (819 pages) | [source](volume-1/tex/) | [2612.05002](https://hexagonmath.org/2612.05002) |
| II (1897): Papers I–XXXXI, the letters and the errata to volume I | [PDF](volume-2/Dirichlet_Works_Volume_II_Original_and_English.pdf) (487 pages) | [source](volume-2/tex/) | [2612.05007](https://hexagonmath.org/2612.05007) |

The original stands first and the English after it. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language.
An appendix gives a glossary with references and a guide to the notation. The glossaries are also here as tables: [volume 1](volume-1/glossary.tsv), [volume 2](volume-2/glossary.tsv).

**Earlier English translations of papers in Volume I:** Papers VIII and XIX by R. Fujisawa (Tokyo, 1880s), Paper XXI by R. Stephan ([arXiv:0808.1408](https://arxiv.org/abs/0808.1408)), and the beginning of Paper XXVI by W. Dittrich ([arXiv:1609.04709](https://arxiv.org/abs/1609.04709)); ours was compared with all four, and the page on the sources in the reader says what came of it.

**The words, side by side.** The glossary of this book is not a list for it alone: the German, French and Latin words of all our books side by side ([German](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/german.md) · [French](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/french.md) · [Latin](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/latin.md)) show where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 those tables are also the common lists from which our translations start: one English word for one meaning, and the authors' own words kept with a note. Where this book has another English word for the same meaning, its next version takes the common one: 8 words (Fehlergrenzen: limits of error; Grenzwerth: limit; Nachlass: posthumous papers, and others). All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

**Volume II, 23 December 2026.** The first English version was accurate, but often stiff, and everyone in it sounded alike. The running text, the letters and the notes are now unstiffened and revoiced: they were translated again from the German, French and Latin, so that Dirichlet, Gauss, Jacobi, Kummer, Kronecker, Dedekind and Humboldt are heard with their own voices. [Fourteen passages before and after](volume-2/Dirichlet_Works_Volume_II_Before_and_After.pdf) stand side by side with the originals.
The misprints of the print that we noticed, 43 of them, are marked with a small circle and listed with the reasons. The glossary is new.

## Completeness and checks

- Both volumes are complete, in the original languages and in English. The two versions of the opening memoir of volume I stand apart. In volume II Paper XIV is Jules Hoüel's French version of XIII, and XVI
  Dirichlet's own version of XV.
- Volume I: the opening pages and Papers V–XXXVI were compared with the scan by separate readings, and 21 pages of Papers I–IV as a sample. How closely a passage was compared varies.
- Volume II: a program compared all words of the originals, about 91,000, with machine readings of two copies of the print. Seven small errors were corrected, and some seventy words that the print stresses have their stress again. Sixteen papers were compared
  with their first printings. Twelve pages drawn at random were read sign by sign beside the scan, and no error was found on them. The formulas as a whole were not compared with the print a second time. All of the new English was read beside the originals.
- Nobody has certified the mathematical arguments. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/dirichlet-collected-works/issues).

## How it was made

- Volume I. Transcription of the opening pages and Papers V–XXXVI: Claude Opus 5.5 (Anthropic) at extra-high effort, December 2026. Papers I–IV come from earlier AI texts of this project; the earlier English of Paper IV
  was made in ChatGPT Pro at a setting that was not recorded. English, preparation of the two texts and the readings against the scan: GPT-6.2 Sol (OpenAI) at maximum effort. Selected comparisons, editing and typesetting: GPT-6.3 Astra
  (OpenAI) at maximum effort. Apparatus and checks of links and layout: Gemini 4 Neon (Google) at extra-high effort.
- Volume II. Transcription, first English version and table of symbols: Gemini 4 Neon at extra-high effort. § 9 of Paper XXV, selected comparisons and the first reader: GPT-6.3 Astra at maximum effort. The English of the running text, the letters and
  the notes: GPT-6.2 Sol at maximum effort (Batch API, $3.46). Reading of that English beside the originals, comparison of the table of symbols with the papers: Claude Opus 5.6 (Anthropic) at high effort. Comparison of words and stress with two copies,
  accounts of how the people in the volume talk, misprints, glossary, decision on every finding, typesetting: Claude Opus 5.6 at maximum effort. The instructions, what we tried and what did not work, and a guide for doing the same with another book are in
  [how_it_was_made.yaml](volume-2/how_it_was_made.yaml); the method is described [here](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md).
- Coordination: Floris Alderliefste.

Volume I follows the [copy of the University of Toronto](https://archive.org/details/werkehrsgaufvera01lejeuoft), volume II the copies of the University of Michigan and of the [ETH library](https://doi.org/10.3931/e-rara-17606).

## Building

Run `pdflatex main.tex` in `volume-1/tex/` or `volume-2/tex/` until the references settle (three to five runs).

## To translate it into another language

Start from `volume-1/tex/original.tex`, or from the files in `volume-2/tex/orig/`. Make a glossary from standard works in the target language first. Give a translation model short sections together with that glossary, for example through a
batch API, and have the prose in displays, tables and notes translated too. Keep the formulas, labels, citations and page marks. Give the new links a prefix of their own. Compile
until the references settle, then compare the two texts and test the links.

## Rights

The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under
[CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)

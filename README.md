# G. Lejeune Dirichlet, collected works — original texts and English translation

Dirichlet's *Werke*, both volumes of the edition of the Berlin Academy: volume I (1889, edited by Leopold Kronecker) and volume II (1897, planned by Kronecker and completed by Lazarus Fuchs).
AI models transcribed the French, German and Latin texts from the scans and translated them into English.

| Volume | Reader | LaTeX | Also on Hexagon |
| --- | --- | --- | --- |
| I (1889): the opening pages and Papers I–XXXVI, with Kronecker's notes | [PDF](volume-1/Dirichlet_Works_Volume_I_Original_and_English.pdf) (817 pages) | [source](volume-1/tex/) | [2612.05002](https://hexagonmath.org/2612.05002) |
| II (1897): Papers I–XXXXI, the letters and the errata to volume I | [PDF](volume-2/Dirichlet_Works_Volume_II_Original_and_English.pdf) (528 pages) | [source](volume-2/tex/) | [2612.05007](https://hexagonmath.org/2612.05007) |

The original stands first and the English after it. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language.
An appendix gives a glossary with references and a guide to the notation.

## Completeness and checks

- Both volumes are complete, in the original languages and in English. The two versions of the opening memoir of volume I stand apart. In volume II Paper XIV is Jules Hoüel's French version of XIII, and XVI
  Dirichlet's own version of XV.
- Volume I: the opening pages and Papers V–XXXVI were compared with the scan by separate readings, and 21 pages of Papers I–IV as a sample. How closely a passage was compared varies.
- Volume II: the record of the model that transcribed it describes a comparison of the 398 printed pages; selected passages were compared again by another model.
- Nobody has certified the mathematical arguments. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/dirichlet-collected-works/issues).

## How it was made

- Volume I. Transcription of the opening pages and Papers V–XXXVI: Claude Opus 5.5 (Anthropic) at extra-high effort, December 2026. Papers I–IV come from earlier AI texts of this project; the earlier English of Paper IV
  was made in ChatGPT Pro at a setting that was not recorded. English, preparation of the two texts and the readings against the scan: GPT-6.2 Sol (OpenAI) at maximum effort. Selected comparisons, editing and typesetting: GPT-6.3 Astra
  (OpenAI) at maximum effort. Apparatus and checks of links and layout: Gemini 4 Neon (Google) at extra-high effort.
- Volume II. Transcription, English, reviews and apparatus: Gemini 4 Neon at extra-high effort. The English of § 9 of Paper XXV (pp. 299–301) comes from an earlier version made in Codex (model and effort not
  confirmed). Selected comparisons, editing and typesetting: GPT-6.3 Astra at maximum effort.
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

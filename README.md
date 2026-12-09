# The Canons and Decrees of the Council of Trent (Waterworth translation, 1848): a corrected text from the scans

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762097.svg)](https://doi.org/10.5281/zenodo.24762097)

Every session, decree, chapter and canon of the Council of Trent (1545–1563), with the Bull of Indiction and Pius IV's Bull of Confirmation, in the English translation by J. Waterworth. Waterworth's is the translation most often quoted in English, and the one reprinted in later collections such as *Dogmatic Canons and Decrees* (1912).

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com), where it can be read a session at a time.
About 95,000 words, in 27 parts.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads, page
numbers and footnotes, breaks words across lines, and is not divided into the Council's own sessions and decrees. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the Council divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with the Latin and with other translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** In November 2026: Hanover College's Historical Texts Project has a transcription of Waterworth's translation, which is not openly licensed and does not record which scan or printing it was made from. Wikisource has a different translation, Theodore Buckley's (1851). No openly licensed, corrected text of Waterworth's translation was found.

## Source

- **Edition:** *The Canons and Decrees of the Sacred and Oecumenical Council of Trent*, translated by the Rev. J. Waterworth (London: C. Dolman, 1848), reprinted by Burns and Oates. In the public domain.
- **Scans** on the Internet Archive, all of this translation:
  - https://archive.org/details/cu31924029369760 (1848)
  - https://archive.org/details/TheCanonsAndDecrees (1848)
  - https://archive.org/details/canonsdecreesofc0000revj (1848)
  - https://archive.org/details/thecanonsanddecr00unknuoft (Burns and Oates, 1888?)
  - https://archive.org/details/canonsdecreesofs0000coun (Burns and Oates, 1896)

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters` (the Bull of Indiction, Sessions I–XXV, the Bull of Confirmation), each with `title`, `subtitle` (the session and its date) and `paragraphs`; a paragraph beginning `## ` is a heading (a decree, chapter or set of canons) |
| `book.txt` | The same, as plain text, with headings in capitals |

## Method

1. **Sessions.** In each scan the Bull of Indiction, each heading from "SESSION THE FIRST" to "SESSION THE TWENTY-FIFTH", and the Bull of Confirmation were found in order. A slightly misread ordinal is still recognized, while "FOURTEENTH" is not taken for "FOURTH". Waterworth's long *History of the Council* before the canons, and the lists of prelates after them, were left out.
2. **Cleaning.** Running heads, page numbers and footnotes were removed, and words broken across lines rejoined.
3. **Comparing scans.** The OCR of the five scans was compared word by word, a session at a time. Where the scans disagree, the reading that is more often a real word is kept. Most OCR errors are random, so two scans rarely misread the same word in the same way, and comparing them removes most errors. A session whose heading a scan missed was left out of that scan's comparison.
4. **Headings.** Lines in capitals (the decrees, "CHAPTER I.", the canons) became headings; a chapter's title, printed under its number, was joined to it. A chapter numeral the OCR could not read was counted on from the chapter before.
5. **Dates.** Each session's subtitle gives its date (for example "Session VI · 13 January 1547"). These were checked against the date printed at the head of each session, which is kept in the text.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `cu31924029369760` | 2.99% |
| The Internet Archive's OCR of scan `TheCanonsAndDecrees` | 2.99% |
| The Internet Archive's OCR of scan `canonsdecreesofc0000revj` | 5.08% |
| The Internet Archive's OCR of scan `thecanonsanddecr00unknuoft` | 3.06% |
| The Internet Archive's OCR of scan `canonsdecreesofs0000coun` | 3.19% |
| **This text** | **0.48%** |

This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names. The scans' OCR also includes Waterworth's history, the lists of prelates and the index.

## Conventions

- Spelling, capitals and punctuation are the book's.
- Words in round brackets are Waterworth's, as printed: he adds them where the English needs a word the Latin leaves out.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. A few headings are garbled. Corrections are welcome.
- **Waterworth's footnotes are left out.** Many give the Latin of a word he translated, or a reference to Scripture or the Fathers.
- **Waterworth's *History of the Council* and the lists of prelates present are not included.**
- Page numbers are not recorded.

## Versions

- **v0.2** (December 2026): 11 footnotes that had run into the text as paragraphs of bare citations were removed, and any sentence a note split across a page was joined again.
- **v0.1** (December 2026): first release.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762097](https://doi.org/10.5281/zenodo.24762097), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762098](https://doi.org/10.5281/zenodo.24762098)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the session and, if you can, the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.

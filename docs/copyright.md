# Cosmopedia Public Edition Guide

The Cosmopedia Public Edition is a concise encyclopedia based primarily on **Wikipedia (CC BY-SA 4.0)** and typeset entirely with open-source fonts. Existing reference encyclopedias were consulted only to select headwords and verify or cite facts.

> This guide explains our copyright compliance principles, writing standards, and limitations for readers. It is not legal advice.

---

## 1. Why We Consider the Public Edition Safe to Publish

Copyright protects creative expression and structure, not the underlying facts. The public edition applies the following measures to all 210,481 entries to reduce copyright risk:

- **Wikipedia as the primary source**: Wikipedia (CC BY-SA 4.0) serves as the primary source, and prose from existing reference encyclopedias is not used.
- **Full-corpus similarity screening**: All 210,481 entries across seven modules, covering both the Multilingual and Korean editions, pass the text-overlap thresholds and cross-language literal-translation checks described in Section 4. There are zero failures.
- **Non-text elements cleared**: Copyrighted images from reference encyclopedias are omitted; the only figures are diagrams the project drew itself as SVG (Section 7), and every PDF font is an open-source font licensed under SIL OFL 1.1.

---

## 2. Original Contributions and Copyright as a Creative Work

The Cosmopedia Public Edition does not summarize a single reference work. It brings together original editorial design, writing, and translation:

- **Cross-lingual synthesis and modular design**: Headwords from four reference encyclopedias in English, Japanese, and Korean were matched across languages. They were then reorganized into four standalone modules: **World** (global topics) and three **Region** modules (**United States**, **Japan**, and **Korea**).
- **New articles and modern updates**: To cover developments from 1995 to 2026, after the reference editions' coverage ended, **2,285 new entries** were written and **39,519 entries** were updated using official statistics, yearbooks, and Wikipedia.
- **Original rewriting and Korean Edition**: Original-language entries were rewritten from scratch, and the World, United States, and Japan modules were translated to create an independent **Korean Edition**.
- **Authority control, indexing, and typography**: Authority control links headwords, native names, and aliases across three languages and was built primarily using **Wikidata**. The edition also has unified indexes for each module, standardized Korean transliterations, and a custom three-column layout.

Under U.S. copyright law (17 U.S.C. §§ 101, 103) and Korean copyright law (Article 6), copyright protects independent written expression. It also protects original compilations when the **selection and arrangement** of material reflect creative judgment. Only two PDFs are published: `Cosmopedia_Multilingual_Edition.pdf` and `Cosmopedia_Korean_Edition.pdf`. The software and typesetting code used to build them are not published.

---

## 3. Permissible Factual Reference from Existing Encyclopedias

Copyright law distinguishes **facts from expression**. The following legal principles explain the boundary between permissible fact-checking and infringement:

- **Facts themselves are not copyrightable** (*Feist Publications, Inc. v. Rural Telephone Service Co.*, U.S. Supreme Court, 1991): Names, dates, places, and figures cannot be monopolized regardless of the effort spent gathering them. Protection for a compilation is limited to its creative selection and arrangement.
- **Historical facts and timelines** (*Hoehling v. Universal City Studios, Inc.*, 2d Cir. 1980; *Nash v. CBS, Inc.*, 7th Cir. 1990): Historical facts and dates belong to the public domain. Consulting existing works as a starting point for fact verification does not infringe copyright so long as the author does not copy the source's phrasing or sentence structure. Korean copyright law follows the same principle.
- **Exclusion of names and short phrases; merger doctrine** (**37 CFR 202.1**): Names, titles, numbers, and short phrases are excluded from copyright. When a concise fact (such as a birthplace, lifespan, or geographic location) can only be stated in a few ways, expression merges with fact and cannot be monopolized.
- **Where infringement begins**: Closely summarizing or appropriating a source's analytical expression and key phrasing (*Wainwright Securities Inc. v. Wall Street Transcript Corp.*, 2d Cir. 1977), or reproducing **fictitious entries (copyright traps)** inserted by publishers to detect copying (such as *Lillian Virginia Mountweazel* in the 1975 *New Columbia Encyclopedia*), constitutes infringement.

**How these principles apply to Cosmopedia**
- Existing reference encyclopedias were used only for **headword selection** and **factual verification or citation** (names, dates, figures, places); **Wikipedia (CC BY-SA 4.0)** is the primary source for article prose.
- The scope of the field overview articles drew on the article outlines of the *Britannica Macropædia* (15th edition).
- Text-overlap thresholds and cross-language translation checks were applied to every entry to prevent copying phrasing.
- Rather than reproducing any single encyclopedia's table of contents or organization, Cosmopedia reorganizes topics across four modules and cross-checks entries against Wikipedia, Wikidata, and official statistics to guard against single-source errors or fictitious entries.

---

## 4. Similarity Screening Criteria

Every entry was compared **individually** with each reference entry on the same topic. This prevents overlap with a single work from being hidden by comparisons with multiple sources.

- **Masking excluded elements (37 CFR 202.1)**: Names, titles, and numbers are masked out before comparison (capitalized words and digits in English; digits in Korean and Japanese).
- **Shared-phrase ratio > 15% fails**: Text is compared in sliding windows of 5 consecutive words (English) or 8 consecutive characters (Korean and Japanese). Windows that are at least half masked are skipped. Neither copyright law nor standards bodies, such as Crossref or the U.S. Office of Research Integrity, set a fixed percentage. We therefore adopted **15%**, the stricter end of the 15–20% range commonly used in academic similarity reviews.
- **Consecutive match length fails**: Any matching stretch longer than **8 words** (English) or **18 characters** (Korean and Japanese), excluding masked names and numbers, fails.
- **Cross-language translation check**: Comparing text only within the same language misses literal translations between languages. For example, `"Tokyo is the capital of Japan."` and `"도쿄는 일본의 수도이다."` share no characters. Reference entries in other languages were therefore translated literally into the article's language, then screened under the same thresholds.

---

## 5. Rewriting Standards and Prompts

For each rewritten entry, the model received a matching **Wikipedia article (primary source)** and a **fact checklist**. If the Wikipedia article covered the same subject, the model gave priority to its facts and newer figures.

**Article rewriting system prompt** (`{style}` specifies the target encyclopedia register for each language)
```text
You write short, original encyclopedia articles for a freely licensed reference book.
Write in {style}.

Inputs:
- WIKIPEDIA: an article that may describe the subject. It is the main fact source when it is about the same subject.
- CHECKLIST: an older article about the subject. Use it only as a list of facts (names, dates, numbers, places)
  to keep. Its wording is protected by copyright.

Rules:
1. First decide whether WIKIPEDIA describes the same subject as CHECKLIST.
2. Include the facts from CHECKLIST that are still correct. When WIKIPEDIA is about the same subject, you may add a
   few important facts from it, and prefer its figures where it is more recent.
3. Never reuse phrases from CHECKLIST and do not follow it sentence by sentence. Build every sentence from scratch
   with your own structure and vocabulary. Do not copy sentences from WIKIPEDIA either.
4. Write natural, connected prose: introduce every person or event before referring to it, and keep dates next to
   their events.
5. Do not start with the headword. Do not add facts that appear in neither input.
6. Keep the length within about 25% of CHECKLIST.
```

**Retry prompt when a draft exceeds the similarity limit**
```text
The draft below is still too close to the protected source. Shared phrases:
{phrases}
Rewrite it with different structure and wording.
```

**Korean Edition translation system prompt**
```text
Translate each encyclopedia article into 간결한 한국어 평서형(~다).
GLOSSARY gives the Korean headword, names, readings and terms to use. Do not copy any sentence from GLOSSARY.
Keep every fact; add nothing. Each article starts with an "ID:" line. Reply with JSON only:
[{"id": "...", "text": "..."}, ...]
```

---

## 6. Limitations

- **Structural similarity in very short entries**: Two- to four-sentence biographical or geographic entries consist of only a handful of core facts, so their sequence of facts may still resemble that of earlier reference works even when rewritten.
- **Limits of prompt-based automated review**: Automated review and revised prompts often only change the order of facts in short entries, or introduce factual errors. For that reason, no automated revision pass was applied after rewriting.
- **Automated checks are not legal clearance**: The 15% and consecutive-match rules are internal screening tools and do not guarantee legal immunity for any individual entry.

---

## 7. Images and Figures

The article text contains no photographs. Reliably matching a photograph to the exact subject of each of 114,000 articles is too difficult, especially for people or places that share a name.

Pictures appear in two forms:

- **Picture plates**: The World module ends with 20 pages of plates, before its cross-references. They contain 1,261 small photographs in five subjects: art of the world (554), animals (197), plants (158), World Heritage cultural sites (177), and natural sites and landscapes (175). Each picture is numbered. A legend beneath the pictures gives each subject's name and country; `*` marks a subject with its own article. The photographs come from Wikimedia Commons. Every file's licence was checked: public domain or CC0 (575), CC BY-SA (532), CC BY (144), and other free licences (10). GFDL-only files are excluded. A work of art is used only if the work itself is out of copyright: it was made before 1900, or its artist died before 1956. Photo credits (file, author, licence) appear in a separate document, not in the books.

**Figures drawn for this project**

- **Newly drawn**: Each figure is a new SVG vector drawing generated by the project's own scripts. The figures are tables such as the periodic table, graphs computed from formulas, schematic diagrams of structures and processes (cross-sections, circuits, machines, manufacturing processes, sports fields, board layouts), and maps.
- **Built from facts**: Values come from the article itself, Wikipedia, Wikidata, or official rules and standards. For example, field dimensions come from the governing body's rules. Captions identify any exaggerated proportions or values used only as examples. Maps are drawn from public-domain Natural Earth data, with a few boundaries from geoBoundaries (CC BY).
- **No copied artwork**: No figure traces or copies an existing illustration, photograph, survey drawing, or map.
- **Same fonts as the text**: Figure labels are set in the OFL fonts listed in Section 8 and converted to outlines, so the PDFs embed no other font.

---

## 8. Fonts

Every font embedded in the public edition PDFs is an open-source font licensed under the **SIL Open Font License 1.1 (OFL)**:

- **English body and headwords**: Liberation Serif, Liberation Sans Bold, Noto Sans Bold
- **Korean and Japanese**: Noto Serif KR/JP, Noto Sans KR/JP
- **Multilingual scripts, symbols, and extended CJK**: Noto Sans and Noto Serif families (Hebrew, Arabic, Devanagari, Sinhala, Thai, Tibetan, Simplified Chinese), Noto Sans Math (mathematical symbols), Noto Sans Symbols / Symbols 2, and HanaMinB (CJK Extension B)

---

## 9. Published Editions and Primary Source License

Only the following two PDFs are published:

- **Multilingual Edition** (`Cosmopedia_Multilingual_Edition.pdf`, 4,167 pages): World (2,954 pp.), Japan (534 pp.), Korea (396 pp.), United States (278 pp.)
- **Korean Edition** (`Cosmopedia_Korean_Edition.pdf`, 3,758 pages): World (2,579 pp.), Japan (531 pp.), Korea (396 pp.), United States (247 pp.)

### About Wikipedia's CC BY-SA 4.0 License

Wikipedia—the primary factual source used to write the public edition—is provided under the **[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)** license:

- **Share and adapt**: Anyone may copy, redistribute, translate, or build upon Wikipedia text for any purpose, including commercial use.
- **Attribution (BY)**: Users must give appropriate credit, provide a link to the license, and indicate if changes were made.
- **ShareAlike (SA)**: Derivative works that directly modify or adapt Wikipedia prose must be distributed under the same **CC BY-SA 4.0** license.

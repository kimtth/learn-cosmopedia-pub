# Cosmopedia Public Edition Guide

The Cosmopedia Public Edition is a concise encyclopedia that uses **Wikipedia (CC BY-SA 4.0)** as its primary source and is typeset exclusively with open-source fonts. Existing reference encyclopedias were used only for headword selection and factual verification or citation.

> This guide explains our copyright compliance principles, writing standards, and limitations for readers. It is not legal advice.

---

## 1. Why We Consider the Public Edition Safe to Publish

Copyright protects creative expression and structure, not underlying facts. The public edition applies the following measures across all 210,554 entries to minimize copyright risk:

- **Wikipedia as the primary source**: Wikipedia (CC BY-SA 4.0) serves as the primary source, and prose from existing reference encyclopedias is not used.
- **Full-corpus similarity screening**: All 210,554 entries across seven modules (both the Multilingual and Korean editions) pass the text-overlap thresholds and cross-language literal-translation checks described in Section 4 (zero failures).
- **Non-text elements cleared**: Copyrighted images from reference encyclopedias are omitted; the only figures are diagrams the project drew itself as SVG (Section 7), and every PDF font is an open-source font licensed under SIL OFL 1.1.

---

## 2. Original Contributions and Copyright as a Creative Work

The Cosmopedia Public Edition is not a summary of any single reference work. It combines original editorial design, writing, and translation:

- **Cross-lingual synthesis and modular design**: Headwords from four reference encyclopedias across English, Japanese, and Korean were cross-matched and reorganized into four standalone modules—**World** (global topics) and three **Region** modules (**United States**, **Japan**, and **Korea**).
- **New articles and modern updates**: To cover developments from 1995 to 2026 after the reference editions ended, **2,266 new entries** were written and **39,050 entries** were updated using official statistics, yearbooks, and Wikipedia.
- **Original rewriting and Korean Edition**: Original-language entries were rewritten from scratch, and the World, United States, and Japan modules were translated to create an independent **Korean Edition**.
- **Authority control, indexing, and typography**: Authority control linking headwords, native names, and aliases across three languages was built primarily using **Wikidata**, alongside unified per-module indexes, standardized Korean transliterations, and a custom three-column layout.

Under U.S. copyright law (17 U.S.C. §§ 101, 103) and Korean copyright law (Article 6), copyright protects both independent written expression and original compilations whose **selection and arrangement** of material reflect creative judgment. Only two PDFs—`Cosmopedia_Multilingual_Edition.pdf` and `Cosmopedia_Korean_Edition.pdf`—are published; the software and typesetting code used to build them are not published.

---

## 3. Permissible Factual Reference from Existing Encyclopedias

Copyright law separates **facts from expression**. Established legal principles draw the line between permissible fact-checking and infringement:

- **Facts themselves are not copyrightable** (*Feist Publications, Inc. v. Rural Telephone Service Co.*, U.S. Supreme Court, 1991): Names, dates, places, and figures cannot be monopolized regardless of the effort spent gathering them. Protection for a compilation is limited to its creative selection and arrangement.
- **Historical facts and timelines** (*Hoehling v. Universal City Studios, Inc.*, 2d Cir. 1980; *Nash v. CBS, Inc.*, 7th Cir. 1990): Historical facts and dates belong to the public domain. Consulting existing works as a starting point for fact verification does not infringe copyright so long as the author does not copy the source's phrasing or sentence structure. Korean copyright law follows the same principle.
- **Exclusion of names and short phrases; merger doctrine** (**37 CFR 202.1**): Names, titles, numbers, and short phrases are excluded from copyright. When a concise fact (such as a birthplace, lifespan, or geographic location) can only be stated in a few ways, expression merges with fact and cannot be monopolized.
- **Where infringement begins**: Closely summarizing or appropriating a source's analytical expression and key phrasing (*Wainwright Securities Inc. v. Wall Street Transcript Corp.*, 2d Cir. 1977), or reproducing **fictitious entries (copyright traps)** inserted by publishers to detect copying (such as *Lillian Virginia Mountweazel* in the 1975 *New Columbia Encyclopedia*), constitutes infringement.

**How these principles apply to Cosmopedia**
- Existing reference encyclopedias were used only for **headword selection** and **factual verification or citation** (names, dates, figures, places); **Wikipedia (CC BY-SA 4.0)** is the primary source for article prose.
- Text-overlap thresholds and cross-language translation checks were applied to every entry to prevent copying phrasing.
- Rather than reproducing any single encyclopedia's table of contents or organization, Cosmopedia reorganizes topics across four modules and cross-checks entries against Wikipedia, Wikidata, and official statistics to guard against single-source errors or fictitious entries.

---

## 4. Similarity Screening Criteria

Every entry was compared **individually** against each reference entry on the same topic, so concentrated overlap with a single work cannot be hidden behind multiple sources.

- **Masking excluded elements (37 CFR 202.1)**: Names, titles, and numbers are masked out before comparison (capitalized words and digits in English; digits in Korean and Japanese).
- **Shared-phrase ratio > 15% fails**: Text is compared in sliding windows of 5 consecutive words (English) or 8 consecutive characters (Korean and Japanese), skipping windows that are at least half masked. Because neither copyright law nor standards bodies (such as Crossref or the U.S. Office of Research Integrity) set a fixed percentage, we adopted **15%**—the stricter end of the 15–20% range commonly used in academic similarity reviews.
- **Consecutive match length fails**: Any matching stretch longer than **8 words** (English) or **18 characters** (Korean and Japanese), excluding masked names and numbers, fails.
- **Cross-language translation check**: Comparing only same-language text misses literal translations across languages (for example, `"Tokyo is the capital of Japan."` and `"도쿄는 일본의 수도이다."` share no characters). To prevent this, reference entries in other languages were first translated literally into the article's language and screened under the same thresholds.

---

## 5. Rewriting Standards and Prompts

For each rewritten entry, the model received the matching **Wikipedia article (primary source)** alongside a **fact checklist**. When Wikipedia covered the same subject, the model prioritized Wikipedia's facts and newer figures.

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
- **Limits of prompt-based automated review**: Rewriting short entries solely through automated review and revised prompts often only shuffles fact order or introduces factual drift, so no automated post-rewrite revision pass was applied.
- **Automated checks are not legal clearance**: The 15% and consecutive-match rules are internal screening tools and do not guarantee legal immunity for any individual entry.

---

## 7. Images and Figures

The public edition PDFs print no photographs, paintings, maps, or other pictures, for three reasons:

- Images from existing reference encyclopedias are copyrighted and cannot be included.
- Even when sourcing replacement images from public repositories, verifying the actual copyright and license status of tens of thousands of individual images is difficult.
- Accurately confirming that an image matches the exact subject of an entry—distinguishing people with the same name, places with shared names, and historical context—is complex and prone to mismatch.

Instead, some articles carry figures drawn for this project:

- **Newly drawn**: Each figure is a new SVG vector drawing generated by the project's own scripts. The figures are tables such as the periodic table, graphs computed from formulas, and schematic diagrams of structures and processes, such as cross-sections, circuits, sports fields, and board layouts.
- **Built from facts**: Values come from the article itself, Wikipedia, Wikidata, or official rules and standards (for example, field dimensions from the rules of the governing body). The caption says so when a proportion is exaggerated or a value is only an example.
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

- **Multilingual Edition** (`Cosmopedia_Multilingual_Edition.pdf`, 4,127 pages): World (2,918 pp.), Japan (533 pp.), Korea (394 pp.), United States (277 pp.)
- **Korean Edition** (`Cosmopedia_Korean_Edition.pdf`, 3,720 pages): World (2,544 pp.), Japan (530 pp.), Korea (394 pp.), United States (247 pp.)

### About Wikipedia's CC BY-SA 4.0 License

Wikipedia—the primary factual source used to write the public edition—is provided under the **[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)** license:

- **Share and adapt**: Anyone may copy, redistribute, translate, or build upon Wikipedia text for any purpose, including commercial use.
- **Attribution (BY)**: Users must give appropriate credit, provide a link to the license, and indicate if changes were made.
- **ShareAlike (SA)**: Derivative works that directly modify or adapt Wikipedia prose must be distributed under the same **CC BY-SA 4.0** license.

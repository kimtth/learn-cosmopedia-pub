# Cosmopedia

Cosmopedia combines four encyclopedias: Britannica Concise, Columbia, MyPedia, and JoongAng. It uses Wikipedia to cover selected developments since those editions were published. Because of copyright, the original text of the four works is used only to select headwords. All article text is rewritten, and new and updated information is added through revisions. 

> “Maybe read through the condensed version of the Encyclopedia Britannica. I'd recommend that. You can always skip subjects ... just jump to the next one.” — **Elon Musk**, [Lex Fridman Podcast #252](https://www.youtube.com/watch?v=DxREm3s1scA)

See the [Preface](docs/preface.md), [Copyright](docs/copyright.md) guide, [How the book was built](docs/build.md), and [Field Overviews](docs/field-overviews.md).

![Sample pages with tables and figures](images/sample_collage.webp)

- **Four standalone volumes**: World covers global topics; the Region modules cover the United States, Japan, and Korea.
- **Overview articles**: Cosmopedia fills gaps in the sources with field surveys, key-concept tables, world-history timelines, and lists of rulers and leaders. Find them in the front matter.
- **113,985 articles**. Source marks overlap: `B` (Britannica Concise) 24,813; `C` (Columbia) 44,591; `M` (MyPedia) 53,481; `J` (JoongAng) 44,197; `w` (Wikipedia additions) 9,770; `U` (yearbook and official-statistics updates) 1,959.
- **Two editions**: Multilingual (4,127 pages) keeps each module's language; Korean (3,720 pages) translates World, United States, and Japan into Korean.
- Pages are 241.4 × 312.4 mm with three columns.
- The colored marks after a headword show which works describe the topic, not that they agree on every fact.

## Why these four works

Cosmopedia aims to give readers a concise view of the whole landscape of knowledge, with each source playing a distinct role.

1. **Why a concise book**: general encyclopedias are too broad and long for a quick read. The internet and generative AI already answer detailed questions. **What remains hard is getting the big picture of unfamiliar fields. A one-volume encyclopedia does that.**
1. Longer, more complex articles also make it harder to maintain **details** and trace **connections between related facts** across entries.
1. **Britannica Concise** provides the **global baseline**. Britannica has been published in many languages (Japanese, Chinese, Korean, Turkish, Polish, Hungarian, Brazilian Portuguese, and Spanish) and influenced independently edited encyclopedias in French and Greek. Britannica Concise is its one-volume edition.
1. **Columbia** complements Britannica as a leading one-volume encyclopedia—its preface calls it "the handiest one-stop, one-volume" reference—adding a second **English-language** and **Western** perspective.
1. **MyPedia** and **JoongAng** add **Asian** and **Eastern** perspectives that Britannica and Columbia alone do not cover.
1. **MyPedia** (Japanese): published by Heibonsha (平凡社), a leading Japanese encyclopedia publisher. Its 1931 encyclopedia established 百科事典 as the standard term for "encyclopedia" across East Asia, and the publisher is also known for Tōyō Bunko (東洋文庫), a major collection of classics from the Islamic world, India, China, Korea, and other parts of Asia.
1. **JoongAng** (Korean): published by JoongAng Ilbo, a major Korean newspaper, with about 47,000 headwords and 6,000 audio-visual items. It is notably strong in IT and technology.
1. Selected MyPedia and JoongAng entries are included in the **World** module to bring an **Eastern perspective** to global topics.

### Where the Data Comes From

| Work | Edition, publisher, and latest year found in source text | Source entries | Source cross-references |
|------|-----------------------------------------------------------|---------------:|-------------------------|
| Britannica Concise Encyclopedia (B)<br>English | © 2006 Encyclopædia Britannica, Inc., Chicago<br>Latest year: 2006 | 25,288 | About 76,000 printed references |
| The Columbia Encyclopedia, Sixth Edition (C)<br>English | Ed. Paul Lagasse, Columbia University Press, © 2000 (PDF text: 2000; electronic reference, © 2022: about 2021)<br>Latest year: 2000 (PDF); about 2021 (electronic) | 49,905<br>(41,547 PDF + 8,358 electronic only) | About 62,000 (print scan estimate); 90,555 links (electronic) |
| 百科事典マイペディア, MyPedia (M)<br>Japanese | Heibonsha (平凡社), 1998<br>Latest year: about 1995 | 53,828 | 192,733 links, excluding standalone redirects |
| 중앙 멀티미디어백과, JoongAng Multimedia Encyclopedia '97 (J)<br>Korean | JoongAng Ilbo (중앙일보사), 1997<br>Latest year: about 1995 | 44,464 | 211,278 links in named entries |

Besides these works and Wikipedia, other references are listed in [Supplementary sources](docs/build.md#supplementary-sources).

## Modules and editions

Region covers the United States, Japan and Korea modules.

| Module | What it holds | Entries | New<br>Updated | Words (Multilingual)<br>(Korean) | Pages (Multilingual)<br>(Korean) |
|--------|---------------|--------:|--------------:|----------------------------------:|----------------------------------:|
| World | Topics of worldwide interest<br>English | 71,909 | 1,667<br>28,409 | 6,730,553<br>4,274,773 | 2,918<br>2,544 |
| Korea | Topics about Korea<br>Korean | 17,267 | 256<br>3,424 | 653,457<br>653,457 | 394<br>394 |
| Japan | Topics about Japan<br>Japanese | 18,376 | 222<br>5,465 | 818,526<br>901,397 | 533<br>530 |
| United States | Topics about the United States<br>English | 6,433 | 121<br>2,149 | 666,010<br>417,692 | 277<br>247 |
| **Total per edition** | | **113,985** | **2,266<br>39,447** | **8,868,546<br>6,247,319** | **4,127<br>3,720** |

**New** counts articles added since the first build. **Updated** counts earlier articles that changed in either language, including edits to text, headwords, dates, or module assignment, not only factual updates.

## Updates since the source years

The four works end around 1995–2006. Selected facts were brought up to date with new articles, new passages, and revised facts such as office holders, organizations, population figures, and people's birth and death years. The sources were Wikipedia, a set of world yearbooks written for 1995–2026, and official records. All of this material is rewritten in new wording. See [Updating facts since the source years](docs/build.md#6-updating-facts-since-the-source-years) for details.

Some articles were also expanded beyond the source texts: 743 STEM articles, 185 overview articles for academic fields and world history, and 1,236 articles with formulas, figures, maps, tables or diagrams, 2,164 in total.

## Subject shares

This table covers all 113,985 articles, including the new W and STEM entries; the shares are approximate. All PERSON entries count under **People**, regardless of field. Other entries are grouped as follows:

- History and politics: history, politics and law, military.
- Science, medicine and technology: life science, physics and chemistry, mathematics, earth and space, technology, medicine.
- Religion, philosophy and thought: religion and myth, philosophy and thought.
- Arts, literature and music: literature, visual arts and architecture, music, performing arts and film, language.
- Economy, law and society: economy and business, society, education and psychology, daily culture, sports and games.
- Other: entries the classifier marked `UNSURE`.

| Subject | World | Korea | Japan | United States |
|---|---|---|---|---|
| **People** | 28.6% | 21.2% | 16.9% | 49.2% |
| **Places and geography** | 16.6% | 10.9% | 24.2% | 34.9% |
| **History and politics** | 7.7% | 25.6% | 14.5% | 5.0% |
| **Science, medicine and technology** | 27.1% | 5.2% | 8.7% | 2.1% |
| **Religion, philosophy and thought** | 4.7% | 4.3% | 5.8% | 0.6% |
| **Arts, literature and music** | 6.8% | 18.2% | 13.1% | 2.1% |
| **Economy, law and society** | 8.5% | 14.5% | 16.8% | 6.1% |
| **Other** | 0.1% | 0.0% | 0.1% | 0.0% |

## Limitations and status

- Authority control combines AI-generated knowledge, Wikidata verification, official terminology, and rule-based audits to ensure cross-translation consistency. Some animal and plant terms may be inaccurate; original headwords are provided for reference.
- Similarity between entries is evaluated using embeddings, rule-based output checks, and LLM-as-a-Judge, with some human review.
- Wikipedia serves as the primary source. Prose from existing reference encyclopedias is excluded; they are used only for fact-checking. Text similarity and potential copying are assessed through automated processes.
- Automated release checks cover copied text, article coverage, and PDF navigation. They do not replace a full visual or translation review.

Read the [Korean (한국어) version](docs/ko-kr/README.md).

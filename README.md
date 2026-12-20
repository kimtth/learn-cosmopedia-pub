# Cosmopedia

Cosmopedia is a concise, one-volume encyclopedia drawing on several reference works. It uses Wikipedia, yearbooks, and official records to keep information up to date. It covers individual topics, academic fields, and world history, with selected biographies, maps, tables, and illustrations.

> “Maybe read through the condensed version of the Encyclopedia Britannica. I'd recommend that. You can always skip subjects ... just jump to the next one.” — **Elon Musk**, [Lex Fridman Podcast #252](https://www.youtube.com/watch?v=DxREm3s1scA)

See the [Preface](docs/preface.md), [Copyright](docs/copyright.md) guide, [How the book was built](docs/build.md), and [Field Overviews](docs/field-overviews.md).

![Sample pages with tables, figures and picture plates](images/sample_collage.webp)

- **Four standalone volumes**: World covers global topics; the Region modules cover the United States, Japan, and Korea.
- **Overview articles**: Field surveys, key-concept tables, world-history timelines, and lists of rulers and leaders help readers explore unfamiliar subjects. 
- **114,905 articles**. Headword matches can overlap: `B` (Britannica Concise) 24,781; `C` (Columbia) 44,408; `M` (MyPedia) 53,396; `J` (JoongAng) 44,164. These counts show whether an identical or similar headword appears in each encyclopedia. `w` marks the 3,077 new headwords added for this edition from Wikipedia and [supplementary sources](docs/build.md#supplementary-sources). Separately, 11,247 articles were expanded with Wikipedia material and 1,959 updated from yearbooks and official statistics; these updates carry no mark.
- **Two editions**: Multilingual (4,426 pages) keeps each module's language; Korean (3,862 pages) translates World, United States, and Japan into Korean.
- Pages are 241.4 × 312.4 mm with three columns.

## Why a concise encyclopedia

- **Why a concise book**: general encyclopedias are too broad and long for a quick read. The internet and generative AI already answer detailed questions. **What remains hard is getting the big picture of unfamiliar fields. A one-volume encyclopedia does that.**
- Longer, more complex articles also make it harder to maintain **details** and trace **connections between related facts** across entries.

## Modules

Region covers the United States, Japan and Korea modules.

| Module | What it holds | Entries | New<br>Updated | Words (Multilingual)<br>(Korean) | Pages (Multilingual)<br>(Korean) |
|--------|---------------|--------:|--------------:|----------------------------------:|----------------------------------:|
| World | Topics of worldwide interest<br>English | 72,641 | 2,914<br>57,119 | 6,952,223<br>4,436,951 | 3,189<br>2,669 |
| Korea | Topics about Korea<br>Korean | 17,449 | 443<br>4,862 | 665,500<br>665,500 | 402<br>402 |
| Japan | Topics about Japan<br>Japanese | 18,382 | 238<br>11,856 | 820,252<br>903,269 | 534<br>533 |
| United States | Topics about the United States<br>English | 6,433 | 122<br>5,701 | 663,597<br>418,092 | 290<br>248 |
| **Total per edition** | | **114,905** | **3,717<br>79,538** | **9,101,572<br>6,423,812** | **4,426<br>3,863** |

**New** counts articles added since the first build. **Updated** counts earlier articles that changed in either language, including edits to text, headwords, dates, or module assignment, not only factual updates.

## Subject shares

All PERSON entries count under **People**, regardless of field. Other entries are grouped as follows:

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

## Reference sources

The reference encyclopedias are consulted only to check for identical or similar headwords and verify facts. These encyclopedias are not the only sources. Wikipedia, yearbooks, and official records support new articles and factual updates. All articles are written independently.

### Encyclopedia editions

- **Britannica Concise** provides the **global baseline**. Britannica has been published in many languages (Japanese, Chinese, Korean, Turkish, Polish, Hungarian, Brazilian Portuguese, and Spanish) and influenced independently edited encyclopedias in French and Greek. Britannica Concise is its one-volume edition.
- **Columbia** complements Britannica as a leading one-volume encyclopedia—its preface calls it "the handiest one-stop, one-volume" reference—adding a second **English-language** and **Western** perspective.
- **MyPedia** and **JoongAng** add **Asian** and **Eastern** perspectives that Britannica and Columbia alone do not cover.
- **MyPedia** (Japanese): published by Heibonsha (平凡社), a leading Japanese encyclopedia publisher. Its 1931 encyclopedia established 百科事典 as the standard term for "encyclopedia" across East Asia, and the publisher is also known for Tōyō Bunko (東洋文庫), a major collection of classics from the Islamic world, India, China, Korea, and other parts of Asia.
- **JoongAng** (Korean): published by JoongAng Ilbo, a major Korean newspaper, with about 47,000 headwords and 6,000 audio-visual items. It is notably strong in IT and technology.
- Selected MyPedia and JoongAng entries are included in the **World** module to bring an **Eastern perspective** to global topics.

Editions, publishers and entry counts are listed in [Editions used](docs/build.md#editions-used).

### Updates since the encyclopedia editions were published

1. See [Updating facts since the encyclopedia editions were published](docs/build.md#6-updating-facts-since-the-encyclopedia-editions-were-published) for details.
2. Yearbooks, official records, and other references are listed in [Supplementary sources](docs/build.md#supplementary-sources).
3. The current edition includes the following. These groups overlap and should not be added together.
- **New STEM concepts and terminology:** Newly added articles cover concepts from university-level textbooks and reference works. Across STEM coverage, 1,067 articles include short explanations of 2,610 technical terms.
- **Field and history overviews:** 328 distinct articles introduce academic fields and world history, with references to standalone articles on key concepts.
- **Figures and tables:** 1,443 articles include figures, maps, tables or diagrams.
- **Picture plates:** The World module ends with 20 pages containing 1,255 freely licensed photographs: 548 of art, 197 of animals, 158 of plants, and 352 of World Heritage sites and landscapes. Each caption names the country, and `*` marks a subject with its own article.

## Limitations and status

- Authority control combines AI-generated knowledge, Wikidata verification, official terminology, and rule-based audits to ensure cross-translation consistency. Some animal and plant terms may be inaccurate; original headwords are provided for reference.
- Similarity between entries is evaluated using embeddings, rule-based output checks, and LLM-as-a-Judge, with some human review.
- Wikipedia serves as the primary source for article text. Text similarity and potential copying are assessed through automated processes.
- Automated release checks cover copied text, article coverage, and PDF navigation. They do not replace a full visual or translation review.

## Companion Projects

### Computer Science Algorithms

[learn-cosmopedia-cs-algo-pub](https://github.com/kimtth/learn-cosmopedia-cs-algo-pub) is a separate project with the same editorial rules. It covers computer science terms, algorithms, and data structures in more depth than the World module.

| Module | What it holds | Entries |
|--------|---------------|--------:|
| Computer Science Algorithms | Computer science terms, algorithms and data structures<br>Korean and English | 1,273 |

### Knowledge Tree

[learn-cosmopedia-knowledge-tree](https://github.com/kimtth/learn-cosmopedia-knowledge-tree) is a web app for building and exploring an interconnected knowledge tree of concepts, ideas, and people.

Read the [Korean (한국어) version](docs/ko-kr/README.md).

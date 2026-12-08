# Cosmopedia

Cosmopedia combines four encyclopedias: Britannica Concise, Columbia, MyPedia, and JoongAng. It uses Wikipedia to cover selected developments since those editions were published. Because of copyright, the original text of the four works is used only to select headwords. All article text is rewritten, and new and updated information is added through revisions. The Common and Local modules draw on English, Japanese, and Korean sources.

> “Maybe read through the condensed version of the Encyclopedia Britannica. I'd recommend that. You can always skip subjects ... just jump to the next one.” — **Elon Musk**, [Lex Fridman Podcast #252](https://www.youtube.com/watch?v=DxREm3s1scA)

See the [Preface](docs/preface.md), [Copyright](docs/copyright.md) guide, and [How the book was built](docs/build.md).

- **Common**: topics of broad international interest, such as major historical figures covered by both Britannica and Columbia.
- **Local**: topics centered on one country or region, such as a Korean place covered only in JoongAng.
- **Modular**: each region (American, Japanese, Korean) is packaged as its own standalone module.

From left to right: the cover, a Common page in English, a Korean page, and a Japanese page. In the Common page, the marks M and J after a headword show which works describe the topic. The Japanese and Korean names follow in brackets.

![Sample pages from three modules](images/sample_collage.webp)

**At a glance**

- 113,830 articles in four modules: `B` 24,813; `C` 44,592; `M` 53,482; `J` 44,199; `w` 9,610; `U` 1,959. Marks overlap.
- Two editions: the **Original** edition (3,987 pages) keeps each module in its own language, and the **Korean** edition (3,594 pages) translates the Common, American, and Japanese modules into Korean.
- These page counts refer to the public editions.
- Pages are 241.4 × 312.4 mm with three columns. Each module has its own index of headwords and lookup names after its text.

## Why these four works

Cosmopedia aims to give readers a concise view of the whole landscape of knowledge, with each source playing a distinct role.

1. **Why a concise book**: general encyclopedias are too broad and long for a quick read. The internet and generative AI already answer detailed questions. **What remains hard is getting the big picture of unfamiliar fields. A one-volume encyclopedia does that.**
1. Longer, more complex articles also make it harder to maintain **details** and trace **connections between related facts** across entries.
1. **Britannica Concise** provides the **global baseline**. Britannica has been published in many languages (Japanese, Chinese, Korean, Turkish, Polish, Hungarian, Brazilian Portuguese, and Spanish) and influenced independently edited encyclopedias in French and Greek. Britannica Concise is its one-volume edition.
1. **Columbia** complements Britannica as a leading one-volume encyclopedia—its preface calls it "the handiest one-stop, one-volume" reference—adding a second **English-language** and **Western** perspective.
1. **MyPedia** and **JoongAng** add **Asian** and **Eastern** perspectives that Britannica and Columbia alone do not cover.
1. **MyPedia** (Japanese): published by Heibonsha (平凡社), a leading Japanese encyclopedia publisher. Its 1931 encyclopedia established 百科事典 as the standard term for "encyclopedia" across East Asia, and the publisher is also known for Tōyō Bunko (東洋文庫), a major collection of classics from the Islamic world, India, China, Korea, and other parts of Asia.
1. **JoongAng** (Korean): published by JoongAng Ilbo, a major Korean newspaper, with about 47,000 headwords and 6,000 audio-visual items. It is notably strong in IT and technology, including entries such as "전기자동차" (electric car), "가상현실" (virtual reality), and "태양전지" (solar cell).
1. Selected MyPedia and JoongAng entries are included in the **Common** module to bring an **Eastern perspective** to global topics.

### Where the Data Comes From

| Work | Edition, publisher, and latest year found in source text | Source entries | Source cross-references |
|------|-----------------------------------------------------------|---------------:|-------------------------|
| Britannica Concise Encyclopedia (B)<br>English | © 2006 Encyclopædia Britannica, Inc., Chicago<br>Latest year: 2006 | 25,288 | About 76,000 printed references |
| The Columbia Encyclopedia, Sixth Edition (C)<br>English | Ed. Paul Lagasse, Columbia University Press, © 2000 (PDF text: 2000; electronic reference, © 2022: about 2021)<br>Latest year: 2000 (PDF); about 2021 (electronic) | 49,905<br>(41,547 PDF + 8,358 electronic only) | About 62,000 (print scan estimate); 90,555 links (electronic) |
| 百科事典マイペディア, MyPedia (M)<br>Japanese | Heibonsha (平凡社), 1998<br>Latest year: about 1995 | 53,828 | 192,733 links, excluding standalone redirects |
| 중앙 멀티미디어백과, JoongAng Multimedia Encyclopedia '97 (J)<br>Korean | JoongAng Ilbo (중앙일보사), 1997<br>Latest year: about 1995 | 44,464 | 211,278 links in named entries |

"Source entries" excludes redirects and entries that only say "See X". The rules are approximate for Columbia and JoongAng, so their counts are estimates.

The marks `B`, `C`, `M`, and `J` after a headword identify the works that cover the topic. They do not imply that the sources agree on every fact. The lowercase `w` marks new articles and expanded passages based on Wikipedia. `U` marks updates from yearbook news and official population, administrative, and statistical records. An article gets `U` only once, even if it has several such updates.

### Where to find each work

Open Library search supplied the ISBNs and work pages below.

| Work | Online version | Book info |
|------|----------------|-----------|
| Britannica Concise (B) | [Britannica](https://www.britannica.com/). The old Concise site is gone. | 2006 edition: [Open Library](https://openlibrary.org/works/OL19468954W), 2,115 pages, ISBN 978-1-59339-293-2 |
| The Columbia Encyclopedia, 6th ed. (C) | [Encyclopedia.com](https://www.encyclopedia.com/) | 2000 edition: [Open Library](https://openlibrary.org/works/OL17011918W), 3,156 pages, ISBN 978-0-7876-5015-5 |
| MyPedia (M) | [Kotobank](https://kotobank.jp/dictionary/mypedia/) | Latest edition: *MyPedia* (新装新訂), 1995, 1,653 pages, ISBN 978-4-582-09631-6. [Bibliographic record](https://www.books.or.jp/book-details/9784582096316) |
| JoongAng '97 (J) | No known online version. | Closest book: 《Eureka 중앙백과사전》 (1995), 2,243 pages. [National Library of Korea catalog](https://www.nl.go.kr/NL/contents/search.do?pageNum=1&pageSize=10&srchTarget=total&kwd=Eureka+%EC%A4%91%EC%95%99백과사전) |

### Works read but not used

Two more one-volume works were extracted and then left out of every module:

| Work | Edition, publisher, and book info | Scan used | Entries extracted |
|------|-----------------------------------|-----------|------------------:|
| Der Brockhaus in einem Band<br>German | Jubiläumsedition 2005, 11th updated edition, F. A. Brockhaus, Leipzig and Mannheim<br>1,024 pages, ISBN 978-3-7653-1681-4. [Open Library](https://openlibrary.org/works/OL9093993W) | [Internet Archive](https://archive.org/details/derbrockhausinei0000unse), 1,030 PDF pages | 26,296 |
| El Pequeño Larousse Ilustrado<br>Spanish | Larousse Editorial, Barcelona, 2019 per the Internet Archive record (the preface says the work began in 1912)<br>[Open Library](https://openlibrary.org/works/OL43191211W) | [Internet Archive](https://archive.org/details/elpequenolaarous0000vari), 1,928 PDF pages | 73,364 |

They were left out for three reasons:

1. **Text quality.** Both are available to this project only as archived PDF scans of the printed books. The text layer comes from OCR (optical character recognition), so it has many reading errors. Some Larousse pages are cut off at the left edge, and some accents are lost. The extracted text does not reliably match what the book prints.
2. **Short entries.** Most entries are one or two lines long, so they add few facts.
3. **Overlap.** Most of their topics are already covered by the four works above.

## Modules and editions

Local (지역편) covers the American, Japanese and Korean modules.

Each module has its own body and its own index of headwords and aliases. Only the Common module starts with the preface and the source legend.

The page counts below refer to the public editions.

| Module | What it holds | Entries | New<br>Updated | Words (Original)<br>(Korean) | Pages (Original)<br>(Korean) |
|--------|---------------|--------:|--------------:|----------------------------------:|----------------------------------:|
| Common | Topics of worldwide interest<br>English | 71,763 | 1,515<br>26,554 | 6,499,832<br>4,109,492 | 2,788<br>2,426 |
| Japanese | Topics about Japan<br>Japanese | 18,375 | 221<br>5,408 | 815,422<br>898,231 | 530<br>528 |
| Korean | Topics about Korea<br>Korean | 17,261 | 250<br>3,293 | 647,229<br>647,229 | 390<br>390 |
| American | Topics about the United States<br>English | 6,431 | 119<br>2,112 | 662,946<br>415,679 | 275<br>246 |
| **Total per edition** | | **113,830** | **2,105<br>37,367** | **8,625,429<br>6,070,631** | **3,987<br>3,594** |

**New** counts articles added since the first build. **Updated** counts earlier articles that changed in either language, including edits to text, headwords, dates, or module assignment, not only factual updates. Each article is counted once in its current module and never in both categories. **Words** are counted from the public-edition text: whitespace-separated words in English and Korean. Japanese has no spaces between words, so its text is split into words with a morphological analyser (fugashi with UniDic); a run of nouns with their prefixes and suffixes counts as one word, like a Korean 어절.

## Updates since the source years

The four works end around 1995–2006. Selected facts were brought up to date with new articles, new passages, and revised facts such as office holders, organizations, population figures, and people's birth and death years. The sources were Wikipedia, a set of world yearbooks written for 1995–2026, and official records. All of this material is rewritten in new wording, never copied. New articles and expanded passages based on Wikipedia are marked `w`. Updates from yearbook news and official records are marked `U`. See [Updating facts since the source years](docs/build.md#6-updating-facts-since-the-source-years) for details.

## Subject shares

This table reflects counts before the final same-headword pass and excludes the 578 new W entries. All PERSON entries count under **People**, regardless of field. Other entries are grouped as follows:

- History and politics: history, politics and law, military.
- Science, medicine and technology: life science, physics and chemistry, mathematics, earth and space, technology, medicine.
- Religion, philosophy and thought: religion and myth, philosophy and thought.
- Arts, literature and music: literature, visual arts and architecture, music, performing arts and film, language.
- Economy, law and society: economy and business, society, education and psychology, daily culture, sports and games.
- Other: entries the classifier marked `UNSURE`.

| Subject | Common | Japanese | Korean | American |
|---|---|---|---|---|
| **People** | 28.4% | 16.4% | 20.7% | 49.1% |
| **Places and geography** | 16.9% | 24.7% | 11.1% | 35.4% |
| **History and politics** | 7.6% | 14.4% | 25.6% | 4.7% |
| **Science, medicine and technology** | 27.2% | 8.8% | 5.3% | 1.9% |
| **Religion, philosophy and thought** | 4.7% | 5.9% | 4.5% | 0.6% |
| **Arts, literature and music** | 6.8% | 13.0% | 18.3% | 2.2% |
| **Economy, law and society** | 8.4% | 16.7% | 14.4% | 6.1% |
| **Other** | 0.1% | 0.1% | 0.0% | 0.0% |

## Limitations and status

- Authority control combines AI-generated knowledge, Wikidata verification, official terminology, and rule-based audits to ensure cross-translation consistency. Some animal and plant terms may be inaccurate; original headwords are provided for reference.
- Similarity between entries is evaluated using embeddings, rule-based output checks, and LLM-as-a-Judge, with some human review.
- Wikipedia serves as the primary source. Prose from existing reference encyclopedias is excluded; they are used only for fact-checking. Text similarity and potential copying are assessed through automated processes.
- Automated release checks cover copied text, article coverage, and PDF navigation. They do not replace a full visual or translation review.

Read the [Korean (한국어) version](docs/ko-kr/README.md).

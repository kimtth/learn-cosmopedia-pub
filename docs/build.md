# How the book was built

Each stage feeds the next. The pipeline ran mostly automatically, with human and model review at the checkpoints below.

<p align="center">
<img src="../images/build-flow.webp" width="480" alt="Flowchart of the build: read the four works, find candidate pairs, judge whether they describe the same subject, group them into concepts, choose the module, write new articles, check and correct them, add revisions from outside sources, and produce the Multilingual and Korean editions.">
</p>

## 1. Reading the sources

| Work | Format and method | Records read | Source entries |
|------|-------------------|-------------:|---------------:|
| Britannica Concise | PDF with a text layer. | 28,293 | 25,288 |
| Columbia | PDF with an OCR text layer, plus the 2022 electronic edition (see below). | 59,548<br>(51,190 PDF + 8,358 electronic only) | 49,905<br>(41,547 PDF + 8,358 electronic only) |
| MyPedia | Dictionary file converted to plain text. | 142,319 | 53,828 |
| JoongAng '97 | WinHelp/MediaView file, decoded with a custom reader. | 46,746 | 44,464 |

Columbia exists as a scanned PDF (3,202 pages) with an error-prone OCR text layer and as a 2022 electronic edition with 46,204 records. The table above counts both: PDF records plus electronic records with no PDF counterpart. Each Columbia entry falls into one of three cases:

- **In both.** The electronic text replaces the OCR text, while the entry keeps its PDF ID.
- **Electronic only.** 8,358 records have no PDF counterpart and are added on top of the PDF count.
- **PDF only.** The OCR text is used after automatic fixes and review, but only when at least one other work also covers the topic. Entries supported only by OCR text are excluded.

Redirects and "See X" entries are not counted as source entries. The extracted text contains minor flaws, such as occasional misparsed headwords or dropped characters. Pictures were also extracted from Britannica Concise, MyPedia, and JoongAng '97, though they are not printed in the books.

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

## 2. Matching entries and choosing headwords

The four works often describe the same subject under different names. Cosmopedia groups matching entries into a single **concept**, writes one article for it, and assigns one headword.

**Matching and merging**

1. **Clean.** Headwords were normalized while preserving their original spelling. Entries that only say "See X" became lookup names (aliases) for X.
2. **Find candidates.** Name rules and embeddings (numeric representations used to find similar text) proposed candidate pairs using each entry's headword and first 220 characters.
3. **Judge.** A language model read up to 700 characters of each entry and answered `same`, `different`, or `unsure` across 159,389 pairs.
4. **Guard.** A `same` verdict was accepted only when the resulting group stayed consistent: two entries from the same work were never merged, and a group was blocked if any internal pair was marked `different` or `unsure`. 74,333 links passed.
5. **Group.** Those links formed 130,303 concepts covering 171,878 member entries. 133 groups were split because biographical entries had conflicting birth or death years.

The process is conservative: it may miss a valid merge by design so that two different subjects are not merged.

**Choosing headwords**

- **English headwords** come from Britannica first, then Columbia. Concepts found only in MyPedia or JoongAng receive an English headword only when it can be sourced or translated with confidence; otherwise they move to the Japan or Korea module.
- **Person headwords** start with the surname, following library name-authority files and language-specific rules.
- **Korean headwords** follow the official Korean rules for foreign-word transliteration.
- When two different subjects share a name, a short qualifier is added to the headword.

**Headword writing rules**

A headword is the common or proper name a reader would look up. Names were checked against Korean encyclopedias and Wikipedia titles, without copying Wikipedia's disambiguation brackets.

- **Facts stay in the text.** A product launch, heritage listing, or death is not added to the headword unless it is a standalone event.
- **Same name, different subjects.** Keep the common name if the opening sentence distinguishes them; add a qualifier only when needed.
- **Places.** Add an administrative qualifier (such as city or state) only to separate places with the same name. Unique place names take no qualifier.
- **Plants and animals.** Use the Korean name at the appropriate taxonomic rank (family, genus, or species). A confirmed scientific name is printed after the source mark; a name covering multiple species is not given a single species' scientific name.
- **Events.** Use the common name, adding a country or year only when needed to identify the event.
- **People and terms.** Use the common Korean spelling for people, with the surname chosen by fixed rules. Technical terms use the widely accepted Korean name, while established forms such as RISC-V or WebRTC remain as they are.
- **Headword versus lookup names.** Official names, abbreviations, alternate spellings, and original-language names go into lookup names rather than the headword.

## 3. Choosing the module

Each concept is assigned by the first rule that applies:

1. A topic in Britannica, or in two or more of the four works, goes to World (Columbia counts as one work; Wikipedia does not count as a work).
2. A topic specific to Korea, Japan, or the United States goes to that country's module.
3. Any other topic of clear worldwide interest goes to World.

Source language alone does not determine the module. Subsequent reviews moved non-local entries out of the Korea and Japan modules into World.

## 4. Writing the articles

Each concept received a new article written in its module's language from all matching source entries. Every sentence was required to cite a source sentence. Automated checks verified citations, numbers, and names and rejected long copied passages; facts on which sources disagreed were omitted. A model also reviewed each article for unsupported claims, shifted meaning, contradictions, and missing core facts.

## 5. Review and correction

- Rewritten and merged articles were compared against their sources and corrected.
- Merges were audited again, starting with cases where sources disagreed (for example, on a person's birth year, given name, or country). When a merge had combined different subjects, each source was returned to its own article, and any orphaned source without an article received a new one.
- Entries sharing a headword were merged if they described the same subject, or given distinguishing headwords otherwise.
- Headwords and Korean spellings of foreign names were checked against the naming rules and corrected.
- Extraction flaws, such as text split across page boundaries, were repaired.

## 6. Updating facts since the source years

The four works end around 1995–2006. The steps below brought selected facts up to date; every change required a source describing the same subject, not merely the same name.

- **Sources.** Offline 2026 Wikipedia snapshots came first, supplemented by official statistics, laws, and institutional records where needed.
- **Wikipedia additions.** Wikipedia supplied 578 new articles on major later subjects and 1,023 passages across 1,021 existing articles. Wikipedia was used solely for facts—its text was rewritten rather than copied. These are called W additions and marked `w`. The edition also includes 796 body replacements and six article merges.
- **Yearbook review.** Annual **yearbooks** (1995–2026) were compiled from Wikipedia and official records. Their topics—along with a checklist of office holders, political parties, and award ceremonies for the same period—were compared against existing articles. Keeping only subjects with lasting importance and solid evidence produced 147 new articles and 34 expanded ones. A later audit checked every new article against the 1995–2026 yearbooks and against Time Person of the Year and world-thinker lists; it added 213 new articles, including 80 people, and filled 251 missing death years. A discovery audit then looked for missing subjects without choosing topics in advance: Wikidata items were matched by sitelink count against the records, with a threshold per domain set where existing coverage is about 75%, and Korean and Japanese Wikipedia pageview leaders were matched separately because those subjects have few language editions. After editorial review it added 380 new articles and about 450 cross-references, some of them after a supplement sentence.
- **People and offices.** Recent deaths, office-holder changes, and prize-winner lists were updated through 2026.
- **Organizations.** 50 company and institution entries were updated for renames, mergers, and closures. Each retains its ID, with the former name pointing to the new headword.
- **Places.** Population figures and Japanese municipal mergers were updated, with each figure stating its reference year.
- **Wording.** *JoongAng* occasionally uses “our country” (우리나라); where the country is clear from context, the explicit country name replaces it.
- **Expanded articles.** 2,164 articles were expanded beyond the source texts: 743 STEM articles, 185 overview articles for academic fields and world history, and 1,236 articles that carry formulas, figures, maps, tables or diagrams. The total is a simple sum; an article in more than one group is counted in each group.

### Supplementary sources

Wikipedia was the main source, but not the only one. These sources also helped choose subjects, check facts, and spell names; their text was not copied.

- **Reference data**: Wikidata for authority control and coverage audits; the [Encyclopedia of Korean Culture](https://encykorea.aks.ac.kr/) (한국민족문화대백과사전) for Korean subjects.
- **Books and subject lists**: Peter Watson's *Ideas* and *The Modern Mind* (intellectual history); Ian Stewart's *In Pursuit of the Unknown: 17 Equations That Changed the World*; the *Britannica Propædia* and [*Gakumon no Shikumi Jiten*](https://ci.nii.ac.jp/ncid/BB21129196) (学問のしくみ事典, ISBN 978-4-534-05368-8) (academic fields); the Millennium Prize Problems; *Time* Person of the Year and world-thinker lists (*Foreign Policy*, *Prospect*).
- **Yearbooks and news**: Wikipedia year pages and current-events portals (1995–2026), official award records, and agency and company announcements.
- **Official statistics**: national statistics offices, such as the U.S. Census Bureau, Japan's e-Stat, and Korea's resident registration statistics.
- **Name spelling**: the National Institute of Korean Language's transliteration rules and Japan's Agency for Cultural Affairs notice on loanword spelling (1991).
- **Maps**: [Natural Earth](https://www.naturalearthdata.com/) public-domain data.

### Revision policy

*MyPedia* covers many Japanese regions and companies and includes population and revenue figures that age quickly.

Company entries are reviewed for current operating status, mergers and acquisitions, and core business activities. Standalone figures likely to go stale are removed, while figures that explain major changes are kept with their reference dates. Indicators of a company's core business or market position are tracked separately when they can be compared consistently.

Regular population updates focus on places with at least 250,000 residents, with exceptions for small countries, territories, capitals, and key administrative centers. Inclusion in the update program does not by itself justify keeping a standalone population figure in an entry.

### Birth and death years

The Korean edition prints a person's birth and death years after the headword. Reviewing 29,633 biographies raised the count with both years confirmed from 15,319 to 21,961; the rest carry a single year, an estimate, an unknown marker, or a disputed marker.

- Korean biographies use the [Encyclopedia of Korean Culture](https://encykorea.aks.ac.kr/) first; other biographies use matching Wikipedia articles.
- A year was added only when the source text explicitly confirmed it for that person; a matching name alone was never treated as sufficient.
- Uncertain dates remain marked as estimates, and a missing death year does not imply that the person is still living.
- Entries covering multiple people, such as a family, carry no lifespan years.

# How the book was built

The output of each stage becomes the input for the next. Most of the pipeline ran automatically, with people and models reviewing the results at the checkpoints described below.

<p align="center">
<img src="../images/build-flow.webp" width="480" alt="Flowchart of the build: read the four works, find candidate pairs, judge whether they describe the same subject, group them into concepts, choose the module, write new articles, check and correct them, add revisions from outside sources, and produce the Multilingual and Korean editions.">
</p>

## 1. Reading the sources

| Work | Format and method | Records read | Source entries |
|------|-------------------|-------------:|---------------:|
| Britannica Concise | PDF with a text layer. | 28,293 | 25,289 |
| Columbia | PDF with an OCR text layer, plus the 2022 electronic edition (see below). | 59,548<br>(51,190 PDF + 8,358 electronic only) | 49,905<br>(41,547 PDF + 8,358 electronic only) |
| MyPedia | Dictionary file converted to plain text. | 142,319 | 53,828 |
| JoongAng '97 | WinHelp/MediaView file, decoded with a custom reader. | 46,746 | 44,462 |
| **Total** | | **276,906** | **173,484** |

Columbia is available in two forms: a scanned PDF (3,202 pages) with an error-prone OCR text layer, and a 2022 electronic edition with 46,204 records. OCR means optical character recognition. The table counts the PDF records plus electronic records that have no PDF counterpart. Each Columbia entry was handled in one of three ways:

- **In both.** The electronic text replaces the OCR text, and the entry keeps its PDF ID.
- **Electronic only.** 8,358 records have no PDF counterpart and are added on top of the PDF count.
- **PDF only.** The OCR text is used after automatic fixes and review, but only when at least one other work also covers the topic. Entries supported only by OCR text are excluded.

Redirects and "See X" entries are excluded from the source-entry counts. The extracted text has minor flaws, including occasional errors in reading headwords and missing characters. Pictures were also extracted from Britannica Concise, MyPedia, and JoongAng '97, but they are not printed in the books.

### Editions used

| Work | Edition, publisher, and latest year found in source text | Source entries | Source cross-references |
|------|-----------------------------------------------------------|---------------:|-------------------------|
| Britannica Concise Encyclopedia (B)<br>English | © 2006 Encyclopædia Britannica, Inc., Chicago<br>Latest year: 2006 | 25,289 | About 76,000 printed references |
| The Columbia Encyclopedia, Sixth Edition (C)<br>English | Ed. Paul Lagasse, Columbia University Press, © 2000 (PDF text: 2000; electronic reference, © 2022: about 2021)<br>Latest year: 2000 (PDF); about 2021 (electronic) | 49,905<br>(41,547 PDF + 8,358 electronic only) | About 62,000 (print scan estimate); 90,555 links (electronic) |
| 百科事典マイペディア, MyPedia (M)<br>Japanese | Heibonsha (平凡社), 1998<br>Latest year: about 1995 | 53,828 | 192,733 links, excluding standalone redirects |
| 중앙 멀티미디어백과, JoongAng Multimedia Encyclopedia '97 (J)<br>Korean | JoongAng Ilbo (중앙일보사), 1997<br>Latest year: about 1995 | 44,462 | 211,278 links in named entries |
| **Total** | | **173,484** | |

### Where to find each work

The ISBNs and links to work pages below were found through Open Library searches.

| Work | Online version | Book info |
|------|----------------|-----------|
| Britannica Concise (B) | [Britannica](https://www.britannica.com/). The old Concise site is gone. | 2006 edition: [Open Library](https://openlibrary.org/works/OL19468954W), 2,115 pages, ISBN 978-1-59339-293-2 |
| The Columbia Encyclopedia, 6th ed. (C) | [Encyclopedia.com](https://www.encyclopedia.com/) | 2000 edition: [Open Library](https://openlibrary.org/works/OL17011918W), 3,156 pages, ISBN 978-0-7876-5015-5 |
| MyPedia (M) | [Kotobank](https://kotobank.jp/dictionary/mypedia/) | Latest edition: *MyPedia* (新装新訂), 1995, 1,653 pages, ISBN 978-4-582-09631-6. [Bibliographic record](https://www.books.or.jp/book-details/9784582096316) |
| JoongAng '97 (J) | No known online version. | Closest book: 《Eureka 중앙백과사전》 (1995), 2,243 pages. [National Library of Korea catalog](https://www.nl.go.kr/NL/contents/search.do?pageNum=1&pageSize=10&srchTarget=total&kwd=Eureka+%EC%A4%91%EC%95%99백과사전) |

### Works read but not used

Two other one-volume works were extracted and reviewed, but neither was included in any module:

| Work | Edition, publisher, and book info | Scan used | Entries extracted |
|------|-----------------------------------|-----------|------------------:|
| Der Brockhaus in einem Band<br>German | Jubiläumsedition 2005, 11th updated edition, F. A. Brockhaus, Leipzig and Mannheim<br>1,024 pages, ISBN 978-3-7653-1681-4. [Open Library](https://openlibrary.org/works/OL9093993W) | [Internet Archive](https://archive.org/details/derbrockhausinei0000unse), 1,030 PDF pages | 26,296 |
| El Pequeño Larousse Ilustrado<br>Spanish | Larousse Editorial, Barcelona, 2019 per the Internet Archive record (the preface says the work began in 1912)<br>[Open Library](https://openlibrary.org/works/OL43191211W) | [Internet Archive](https://archive.org/details/elpequenolaarous0000vari), 1,928 PDF pages | 73,364 |

They were left out for three reasons:

1. **Text quality.** Both are available to this project only as archived PDF scans of the printed books. The text layer comes from OCR (optical character recognition), so it has many reading errors. Some Larousse pages are cut off at the left edge, and some accents are lost. The extracted text does not reliably match what the book prints.
2. **Short entries.** Most entries are one or two lines long, so they add few facts.
3. **Overlap.** Most of their topics are already covered by the four works above.

## 2. Matching entries and choosing headwords

A detailed Korean explanation of each step and its counts is in [entry-matching.md](ko-kr/entry-matching.md).

The four works often use different names for the same subject. Cosmopedia groups entries about the same subject into a single **concept**, then writes one article and assigns one headword to that concept.

**Matching and merging**

1. **Clean.** Headwords were normalized for comparison; the printed headword keeps the original spelling. Entries that only say "See X" became lookup names (aliases) for X.
2. **Find pairs.** Two entries from different works became a candidate pair when their normalized headwords matched or their embeddings (number lists that represent meaning) were similar.
3. **Judge.** A language model read the start of both entries and decided whether they describe the same subject.
4. **Join.** Each "same subject" pair joined two groups, unless another answer within the groups disagreed or both groups already held an entry from the same work.
5. **Cut.** Joins between people with conflicting life dates were cut.
6. **Result.** The 173,484 source entries in the table above, minus 1,606 Columbia entries whose scanned text could not be read, gave 171,878 entries. They formed **130,303 concepts**.

By source: 103,135 concepts come from one work (MyPedia 36,175, Columbia 31,158, JoongAng 26,521, Britannica 9,281), 16,725 from two (JoongAng + MyPedia 6,117, Britannica + Columbia 5,628, and others), 6,479 from three, and 3,964 from all four.

The process deliberately favors caution. It may miss a valid merge, but this reduces the risk of combining two different subjects.

**Choosing headwords**

- **English headwords** come from Britannica first, then Columbia. A concept found only in MyPedia or JoongAng receives an English headword only if that name can be verified in a source or translated with confidence. Otherwise, it moves to the Japan or Korea module.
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

Each concept is assigned to a module using the first rule that applies:

1. A topic in Britannica, or in two or more of the four works, goes to World (Columbia counts as one work; Wikipedia does not count as a work).
2. A topic specific to Korea, Japan, or the United States goes to that country's module.
3. Any other topic of clear worldwide interest goes to World.

Source language alone does not determine the module. Subsequent reviews moved non-local entries out of the Korea and Japan modules into World.

## 4. Writing the articles

Each concept received a new article in its module's language, based on all matching source entries. Every sentence had to cite a source sentence. Automated checks verified citations, numbers, and names, and rejected long copied passages. Facts on which the sources disagreed were omitted. A model also checked each article for unsupported claims, changes in meaning, contradictions, and missing core facts.

## 5. Review and correction

- Rewritten and merged articles were compared against their sources and corrected.
- Merges were audited again, starting with cases where sources disagreed (for example, on a person's birth year, given name, or country). If a merge had combined different subjects, each source was returned to its own article. A source entry left without an article received a new one.
- Entries sharing a headword were merged if they described the same subject, or given distinguishing headwords otherwise.
- Headwords and Korean spellings of foreign names were checked against the naming rules and corrected.
- Extraction flaws, such as text split across page boundaries, were repaired.

## 6. Updating facts since the encyclopedia editions were published

The review focused on developments since the original works appeared and on gaps in their coverage. New articles covered subjects of lasting importance. Existing articles were updated to reflect changes in public office, awards, organizations, population, and administrative boundaries. Each revision required evidence about the same subject, not just a matching name.

Field overviews and world history articles were expanded to show how topics fit together. Formulas, diagrams, maps, and [illustrations](copyright.md#7-images-and-figures) supplemented the text where they made an explanation clearer.

### Supplementary sources

Offline Wikipedia snapshots were the main source for updates. Additions based on Wikipedia are marked `w`. All new text was written in the compiler's own words.

- **Yearbooks and current events.** The compiler assembled [yearbooks](../world-yearbook/README.md) from Wikipedia year pages, current-events portals, and official records. Comparing them with existing articles and lists of officeholders, political parties, and award ceremonies helped identify omissions.
- **People and awards.** *Time* Person of the Year and lists of leading thinkers from *Foreign Policy* and *Prospect* guided the biographical review. Official records helped verify changes in office and lists of prizewinners. For Korean biographies, the [Encyclopedia of Korean Culture](https://encykorea.aks.ac.kr/) (한국민족문화대백과사전) was a key source for birth and death years.
- **Identity and coverage.** Wikidata helped match names across languages. The number of Wikipedia language editions covering each subject helped flag gaps within each field. Pageviews on Korean and Japanese Wikipedia highlighted locally important topics covered in few other languages.
- **Organizations.** Laws and announcements from public agencies and companies helped verify name changes, mergers, and closures. Former names point to the updated entries.
- **Places and statistics.** Population figures came from sources such as the U.S. Census Bureau, Japan's e-Stat, and Korea's resident registration statistics. The review also covered Japanese municipal mergers. Population figures include their reference year.
- **Field overviews.** The *Britannica Propædia* and [*Gakumon no Shikumi Jiten*](https://ci.nii.ac.jp/ncid/BB21129196) (学問のしくみ事典, ISBN 978-4-534-05368-8) guided the organization of academic fields. Article outlines from the *Britannica Macropædia* (15th edition) helped identify gaps in the arts, literature, religion, law, education, technology, and industry.
- **Intellectual history.** Peter Watson's *Ideas* and *The Modern Mind* helped identify missing subjects and entries that needed fuller treatment.
- **Thinkers.** Four Korean guides to modern thinkers helped identify missing biographies: *103-in-ui Hyeondae Sasang* (103인의 현대사상, Minumsa, 2003, ISBN 978-89-374-2298-0), *Widaehan Asia* (위대한 아시아, Hwanggeumgaji, 2003, ISBN 978-89-8273-464-9), Kim Sang-hwan (ed.), *Segye Jisigin Jido* (세계 지식인 지도, Sancheoreom, 2002, ISBN 978-89-90062-00-0), and Choi Seong-il, *Chaek-euro Mannaneun Sasangga-deul* (책으로 만나는 사상가들, Korea Publishing Marketing Institute, 2011, ISBN 978-89-89420-70-5). Three more Korean books were also checked: Nam Gyeong-tae, *Hannune Ingneun Hyeondae Cheolhak* (한눈에 읽는 현대 철학, Humanist, 2012, ISBN 978-89-5862-498-1); *20segi Sasang Jido* (20세기 사상 지도, Bookie, 2012, ISBN 978-89-6051-245-0); and Kim Hwan-seok et al., *21segi Sasang-ui Choejeonseon* (21세기 사상의 최전선, Iseonggwa Gamseong, 2020, ISBN 979-11-5869-537-8). Japanese guides included *20 Seiki Shisōka Jiten* (20世紀思想家事典, Seishin Shobō, 2001, ISBN 4-414-01101-9), a translation of *Thinkers of the Twentieth Century* (Macmillan, 1983). Others were *Oboete Okitai Hito to Shisō 100-nin* (覚えておきたい 人と思想100人, Shimizu Shoin, 2014, ISBN 978-4-389-50039-9) and Ogawa Hitoshi's *Imakoso Shiritai Nihon no Shisōka 25-nin* (いまこそ知りたい日本の思想家25人, Kadokawa, 2017, ISBN 978-4-04-400234-3). McKenzie Wark's *General Intellects: Twenty-One Thinkers for the 21st Century* (Verso, 2017, ISBN 978-1-78478-571-6) covered recent thinkers. Being listed in a book did not by itself justify an entry. A person was added only when they had a lasting influence on their field.
- **Korean history.** The textbook glossary on the National Institute of Korean History's [Uri Yeoksa Net](https://contents.history.go.kr/front/tg/list.do?treeId=0100) (우리역사넷) helped identify missing terms in Korean history.
- **Mathematics.** The contents of *The Princeton Companion to Mathematics* and *The Princeton Companion to Applied Mathematics* guided the review of pure and applied mathematics. Other references included Ian Stewart's *In Pursuit of the Unknown: 17 Equations That Changed the World* and the Millennium Prize Problems.
- **Science and engineering.** Textbook and course outlines guided the choice of topics and formulas. Sources included OpenStax [*Chemistry 2e*](https://openstax.org/details/books/chemistry-2e) and [*Biology 2e*](https://openstax.org/details/books/biology-2e), *Campbell Biology*, Halliday's *Fundamentals of Physics*, Kreyszig's *Advanced Engineering Mathematics*, and MIT OpenCourseWare courses 18.02 (multivariable calculus), 18.03 (differential equations), and 18.06 (linear algebra).
- **Names and wording.** Foreign names followed the National Institute of Korean Language's transliteration rules and the Japanese Agency for Cultural Affairs' [1991 notice on loanword spelling](https://www.bunka.go.jp/kokugo_nihongo/sisaku/joho/joho/kijun/naikaku/gairai/index.html). Where the context was clear, the country name replaced *JoongAng*'s “our country” (우리나라).
- **Figures and maps.** Diagrams of vehicles, ships, machinery, and manufacturing processes drew on article facts and technical standards. Maps of administrative divisions and major cities used [Natural Earth](https://www.naturalearthdata.com/) data, with some boundaries from geoBoundaries.
- **Picture plates.** Photographs from Wikimedia Commons illustrate art, animals, plants, World Heritage sites, and natural landscapes. See [image sources and licenses](copyright.md#7-images-and-figures).

### Revision policy

*MyPedia* covers many Japanese regions and companies and includes population and revenue figures that age quickly.

Company entries are reviewed for current operating status, mergers and acquisitions, and core business activities. Standalone figures that are likely to become outdated are removed. Figures that explain major changes are kept with their reference dates. Indicators of a company's core business or market position are tracked separately when consistent comparisons are possible.

Regular population updates focus on places with at least 250,000 residents, with exceptions for small countries, territories, capitals, and key administrative centers. Inclusion in the update program does not by itself justify keeping a standalone population figure in an entry.

### Birth and death years

The Korean and Multilingual editions print the same birth and death years after a person's headword. A review of 29,633 biographies increased the number with both years confirmed from 15,319 to 21,961. The remaining entries carry a single year or mark an unconfirmed year with `?`.

- Korean biographies use the [Encyclopedia of Korean Culture](https://encykorea.aks.ac.kr/) first, Japanese biographies use Japanese Wikipedia first, and other biographies use the matching English Wikipedia article.
- A year was added only when the source text explicitly confirmed it for that person; a matching name alone was never treated as sufficient.
- An estimated year takes `?` after it, as in `(1470?~1506)`, and an unknown year is written `?`. No edition uses `c.` or similar words. Every language uses `~` as the separator: `(1927~2019)`, `(1945~)`, `(?~1362)`. BC dates use the form `(63 BC ~ AD 14)`. A missing death year does not imply that the person is still living.
- Entries covering multiple people, such as a family, carry no lifespan years.

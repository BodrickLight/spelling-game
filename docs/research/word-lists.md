# Which UK English word lists can we use?

Research for [issue 3](https://github.com/bodricklight/spelling-game/issues/3), checked 1 January 2027. This is not legal advice.

**How it was checked:** most source sites were blocked to direct fetching, so those claims come from search-engine extracts of the linked page. Claims marked **[read]** come from files opened directly. Before any data is committed, someone should open the licence pages listed under "Open questions".

## Short answer

- **Yes, we can build the Built-in Words legally.** The national curriculum lists are official, UK-spelt, and free to copy under the Open Government Licence (OGL) with a credit.
- **Do not stop at the years 3-6 lists.** "Because" is on the *year 2* list, and everyday slips tend to be in such words.
- **Use CYP-LEX to prioritise.** It counts words in 1,200 books popular with UK children, and its project page says CC BY 4.0.
- **Write our own example sentences, short definitions and wrong spellings.** For a few hundred words this is easier and cleaner than adapting a dataset.
- **Keep real misspelling collections, and commercial "most misspelt" lists, out of the repo.** Use them only as background reading.

## Comparison

"Commit" means copying it, or a derived file, into this public repo.

| Source | Supplies | Licence | Format | UK spelling | Quality for us | Commit? |
|---|---|---|---|---|---|---|
| National curriculum, English Appendix 1 | About 200 statutory words, patterns, homophones | OGL v3.0 | PDF | Yes | High | **Yes**, with credit |
| CYP-LEX | Word frequency by age band | CC BY 4.0 on project page | CSV | Mixed UK and US | High for ranking; needs filtering | **Yes**, own columns only |
| ESDB (formerly SCOWL) | UK spelling check | Permissive; keep notice | Generated text list | Selectable | Good for validation | Yes, if needed |
| Open English WordNet | Definitions, some examples | CC BY 4.0 plus WordNet licence | YAML, XML, RDF | Both | Adult wording; gaps | Possible, not advised |
| Wiktionary, and Simple English edition | Definitions, examples | CC BY-SA 4.0 (Simple English not confirmed) | Wiki dumps, JSON | Both | Uneven | Only in a separate file |
| Tatoeba | Example sentences | CC BY 2.0 France | Downloads | Mixed | Unvetted | Possible, not advised |
| Wikipedia misspellings and homophones | Wrong spellings, homophones | CC BY-SA 4.0 | Text, `wrong->right` | Mixed | Editors' typos, not children's | Only in a separate file |
| Birkbeck corpus | Real UK misspellings, many by children | CC BY-NC-SA 3.0 | Text | Yes | Relevant but old and noisy | No |
| SUBTLEX-UK | BBC subtitle frequency, including CBeebies and CBBC | **Unclear** | Zip, CSV | Yes | High | No |
| Children's Printed Word Database | Frequency, ages 5-9 | None found | Website | Yes | Superseded | No |
| Oxford Children's Corpus | Children's reading and writing | Restricted | Not public | Yes | Excellent, but closed | No |
| EdShed and LbQ rankings | Words UK pupils often get wrong | Proprietary or none found | Web articles | Mostly | Useful background | No |

## Findings

### Curriculum lists

- [English Appendix 1](https://assets.publishing.service.gov.uk/media/5a7ccc06ed915d63cc65ce61/English_Appendix_1_-_Spelling.pdf) has a statutory list for years 3-4 and one for years 5-6. It refers to "the 100 words in each list", and describes them as a mix of words pupils use often and words they often misspell.
- The same document has year 2 "common exception words", including "because", "door", "floor" and "find". It also groups words by Spelling Pattern, such as prefixes, and adds notes on word origins.
- It lists homophones too: for years 3-4, pairs such as accept/except, brake/break and weather/whether; for years 5-6, pairs such as practice/practise and licence/license.
- Licence: [GOV.UK's terms](https://www.gov.uk/help/terms-conditions) put its content under OGL v3.0 unless stated otherwise. An archive record for the [primary framework](https://dera.ioe.ac.uk/id/eprint/18300/) also gives OGL. OGL permits reuse, including adaptation, with attribution. The PDF's own notice was not seen.
- [Letters and Sounds](https://assets.publishing.service.gov.uk/media/5a7aa7b6e5274a34770e630c/Letters_and_Sounds_-_DFES-00281-2007.pdf) (2007) also has high-frequency word lists, but CYP-LEX covers that need, so its copyright notice was not pursued.

### Words UK children misspell

- [Oxford University Press research](https://www.inkl.com/news/why-children-find-it-easier-to-spell-pterodactyl-and-hermione) on 33 million words by children aged 7-13 found everyday words such as "doesn't", "until" and "different" in the top ten misspellings, while rarer words such as "pterodactyl" were usually right (press report). This is the best evidence for practising common words.
- [EdShed's 2025 UK top ten](https://blog.edshed.com/the-top-misspelled-words-of-2025/) is sketch, mischievous, February, couldn't, mustn't, license, definitely, indefinite, convenience, preferred. It reflects words practised in its own product, not free writing. Its [terms](https://www.edshed.com/en-us/Terms) claim ownership of its content.
- [LbQ's year 6 analysis](https://primary.lbq.org/hub/top-year-6-spelling-words-mistakes) ranks "accommodate" worst (36% right first time). It names suffixes, double letters and phonetic spelling as the main error types. No reuse licence was found.
- [Cambridge Assessment](https://www.cambridgeassessment.org.uk/images/109772-all-the-right-letters-just-not-necessarily-in-the-right-order.-spelling-errors-in-a-sample-of-gcse-english-scripts.pdf) found that 34 of 345 errors in a GCSE sample were homophones, chiefly there/their, knew/new and know/no. The pupils were older and the sample small.

### Frequency

- [CYP-LEX](https://osf.io/squ49) covers 1,200 books, 400 in each of three bands: 7-9, 10-12 and 13+. Its project page lists CC BY 4.0. The [paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC11607844/) describes the method.
- **[read]** The authors' [website repository](https://github.com/KathyRastle/cyp-lex) holds the data as CSV. Cleaning needed:
  - US spellings sit beside UK ones. In the 7-9 band "favourite" appears 884 times and "favorite" 339; "realize" (381) beats "realise" (336).
  - Common contractions are split, so "couldn't" has no entry. Rank those by hand.
  - It includes names, and swearing in the combined file. Use it to rank a reviewed list, never to generate one.
- **[read]** Those CSVs also embed SUBTLEX-UK and Children's Printed Word Database columns. Drop these: CYP-LEX's licence may not cover them.
- SUBTLEX-UK's licence is contradictory. A [third-party package](https://rdrr.io/github/JackEdTaylor/LexOPS/f/inst/extdata/data-licenses/SUBTLEX-UK-LICENSE.md) says non-commercial, no derivatives; the [paper's record](https://nottingham-repository.worktribe.com/output/721845) points to CC BY, which may cover only the paper. No licence was found for the [download](https://shiny.psychology.nottingham.ac.uk/lpzwjv/SUBTLEX-UK) itself.
- The [Children's Printed Word Database](https://www1.essex.ac.uk/psychology/cpwd/) covers ages 5-9, was last updated in about 2003, and is described in the CYP-LEX paper as no longer available.
- The [Oxford Children's Corpus](https://corp.oup.com/spotlights/how-language-shapes-young-learners-oxford-childrens-corpus/) holds over 500 million words. The [CYP-LEX authors](https://publications.aston.ac.uk/id/eprint/48646/1/korochkina-et-al-2024-the-children-and-young-people-s-books-lexicon-_cyp-lex_-a-large-scale-lexical-database-of-books.pdf) say access is restricted.

### Definitions and example sentences

- **[read]** [Open English WordNet](https://github.com/globalwordnet/english-wordnet/blob/main/LICENSE.md) is CC BY 4.0 and also requires credit to Princeton WordNet. It has no entry for "because", "although", "until" or "their". Its wording is adult: "separate" is "independent; not united or joint".
- [Wiktionary](https://en.wiktionary.org/wiki/Wiktionary:Copyrights) text is CC BY-SA 4.0 and GFDL: credit it, and share adaptations under the same licence. The Simple English edition aims at learners, but its [copyright page](https://simple.wiktionary.org/wiki/Wiktionary:Copyrights) extract did not confirm the current text licence.
- [Tatoeba](https://tatoeba.org/en/terms_of_use) sentences need attribution to each author. They are volunteer-written and not vetted for children.

### Real misspellings

- The [Birkbeck corpus](https://ota.bodleian.ox.ac.uk/repository/xmlui/handle/20.500.12024/0643?show=full) includes 1960s Cambridge schoolchildren's spellings, sampled from age 9. It is CC BY-NC-SA 3.0. That would probably allow a free game, but it puts non-commercial, share-alike terms on the file and anything adapted from it.
- The author's [simpler download](https://titan.dcs.bbk.ac.uk/~roger/corpora.html) has 36,133 misspellings of 6,136 words: one per line, beneath the correct word marked `$`. He warns that it includes very poor spellers tested far beyond their ability. That page's extract gave no licence, so assume the same terms.
- [Wikipedia's machine-readable list](https://en.wikipedia.org/wiki/Wikipedia:Lists_of_common_misspellings/For_machines) exists to fix typing errors in articles, so few entries will be Phonic Misspellings. It is under [Wikipedia's CC BY-SA 4.0 terms](https://en.wikipedia.org/wiki/Wikipedia:Copyrights), as is its [homophones list](https://en.wikipedia.org/wiki/Wikipedia:Lists_of_common_misspellings/Homophones).

### UK spelling check

- **[read]** [ESDB](https://github.com/en-wl/wordlist) can generate a British "-ise" list. Its [notice](https://github.com/en-wl/wordlist/blob/master/Copyright) allows use, changes and redistribution if the copyright text is kept. Larger lists (above size 80) carry an extra notice.

### Copying part of a restricted list

Individual words are free to use, but UK [database right](https://www.legislation.gov.uk/uksi/1997/3032/regulation/16) covers taking a substantial part of a protected database, and repeated small takings can add up. So do not rebuild a proprietary ranking in the repo. Choosing our own words, informed by several sources, is the safer route.

## Recommended combination

1. **Core:** both statutory lists, the year 2 exception words, and the curriculum homophones (OGL).
2. **Top-up:** a hand-picked set of common, hard-to-sound-out words, including contractions such as "doesn't".
3. **Order:** rank with CYP-LEX's 7-9 and 10-12 bands (CC BY). Put common words the Player gets wrong before rare statutory ones such as "accommodate".
4. **Text:** write an example sentence for every word; write a definition only where meaning matters, mainly for homophones.
5. **Wrong spellings:** write one to three plausible Phonic Misspellings per word for "pick the correct spelling", and check that none is a real word. Prefer the Player's own past mistakes once the game has some, stored only on their PC.
6. **Check:** compare every word with a British ESDB list during the build, and have the Grown-up look over the list.
7. **Credit:** add a credits file and an in-game credits screen for OGL and CC BY. Suggested OGL line: "Contains public sector information licensed under the Open Government Licence v3.0."

Added Words from the Grown-up should outrank all of these: they are the only direct evidence of the Player's problem words.

## Open questions

- **Confirm by eye before committing data:** the notice inside the Appendix 1 PDF, and the licence on the CYP-LEX project page. If CYP-LEX disappoints, rank by hand; nothing else depends on it.
- **How many Built-in Words go in the first version?** The statutory lists alone give about 200. A smaller, better-prioritised set may be enough.
- **Could seeing wrong spellings teach them?** That belongs to the research on how spelling is learnt, and decides whether point 5 is needed.
- **-ise or -ize?** Both are valid UK spellings. Suggest teaching "-ise" and accepting "-ize".
- **SUBTLEX-UK** needs its authors' written permission if spoken-language frequency ever matters. It does not seem worth asking now.

# Third-party data notices

The [MIT code license](LICENSE) does not relicense dictionary data. Keep these
notices when redistributing the bundled entries. Pinned revisions, file paths,
retrieval dates and SHA-256 hashes are in `data/sources.yaml` in the source repository.

## Sources by entry

The links identify the source forms. We selected a subset and assigned
canonical forms, tiers and matching rules locally. The sources do not make
moderation decisions for this package.

| Entry | Source | License |
| --- | --- | --- |
| ㅅㅂ (initials) | [Xim-ya pattern](https://github.com/Xim-ya/korean_profanity_filter/blob/9952105318d1644a2ccf294e875d8b5d62b2bbaa/lib/src/profanity_filter.dart#L8) | MIT |
| ass | [LDNOOBW en](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words/blob/5faf2ba42d7b1c0977169ec3611df25a3c08eb13/en#L11) | CC-BY-4.0 |
| fuck | [LDNOOBW en](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words/blob/5faf2ba42d7b1c0977169ec3611df25a3c08eb13/en#L152) | CC-BY-4.0 |
| 10새끼 | [Doublem](https://github.com/doublems/korean-bad-words/blob/96d6ce489b64fcf258cd4c25b9a1b3a62b0f5558/korean-bad-words.md#L16) | MIT |
| 10jil | [Doublem (10JIL)](https://github.com/doublems/korean-bad-words/blob/96d6ce489b64fcf258cd4c25b9a1b3a62b0f5558/korean-bad-words.md#L31) | MIT |
| 18넘 | [Doublem](https://github.com/doublems/korean-bad-words/blob/96d6ce489b64fcf258cd4c25b9a1b3a62b0f5558/korean-bad-words.md#L39) | MIT |
| 오랄 | [Doublem](https://github.com/doublems/korean-bad-words/blob/96d6ce489b64fcf258cd4c25b9a1b3a62b0f5558/korean-bad-words.md#L2367) | MIT |
| 관장 | [관장10](https://kdict.korean.go.kr/standard/search/searchView.do?wordNo=31273&searchKeywordTo=3) | CC-BY-SA-2.0-KR |
| 수간 | [수간05](https://kdict.korean.go.kr/standard/search/searchView.do?wordNo=196682&searchKeywordTo=3) | CC-BY-SA-2.0-KR |
| 시간 | [시간04](https://kdict.korean.go.kr/standard/search/searchView.do?wordNo=448126&searchKeywordTo=3) | CC-BY-SA-2.0-KR |
| 토토 | [Open Korean Text](https://github.com/open-korean-text/open-korean-text/blob/74cc4ae7d3dab232747cd5ddb723e4b73c476e4f/src/main/resources/org/openkoreantext/processor/util/noun/spam.txt#L19) | Apache-2.0 |
| 시발, 새끼, 쉬발, 씌발, 씨빨, ㅅㅂ (literal), ^^ㅣ발 | [Xim-ya roots and local variants](https://github.com/Xim-ya/korean_profanity_filter/blob/9952105318d1644a2ccf294e875d8b5d62b2bbaa/lib/src/profanity_filter.dart#L8) | MIT |
| 씨발, 병신, 개새끼 | [LDNOOBW ko](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words/blob/5faf2ba42d7b1c0977169ec3611df25a3c08eb13/ko) | CC-BY-4.0 |

## Attribution and changes

- Xim-ya/korean_profanity_filter and doublems/korean-bad-words: reviewed
  pattern roots and selected terms respectively. The initials rule uses
  the same consonant pair as the literal rule. We lowercased 10JIL.
- List of Dirty, Naughty, Obscene, and Otherwise Bad Words contributors:
  selected terms from the Korean and English lists, distributed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- 국립국어원, 표준국어대사전 (National Institute of Korean Language): three
  headword spellings only. We omitted homonym numbers, definitions, examples
  and media. These entries and adaptations of them remain under
  [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/).
  [Source policy](https://kdict.korean.go.kr/info/copyright) · [XML snapshot](https://github.com/spellcheck-ko/korean-dict-nikl/tree/42c0d01889f34536e9cf94fe57f62bd2055b1bde/stdict).
- Open Korean Text, Copyright 2014 Twitter, Inc.: one spelling selected
  from the spam noun list for opt-in matching. No upstream word list is bundled.
  See the [Apache License 2.0](LICENSE-Open-Korean-Text.txt) included with the package.

## MIT terms for the two MIT sources

~~~text
Copyright (c) 2023 XimYa
Copyright (c) 2019 Doublem.org

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

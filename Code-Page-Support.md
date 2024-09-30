We currently support code page decoding, but only for a limited number of code pages.

We welcome contributions to complete the remaining single-byte character code pages listed here: [Epson POS Code Pages](https://download4.epson.biz/sec_pubs/pos/reference_en/charcode/index.html).

To add support for a code page, you need to create a file for it in the `decode` module. The file should be named in the format:

`codepage_1_cp1234.rs`

- The first number (`1`) represents the command number for the code page.
- `cp1234` is the code page name.

### Code Pages Status

Below is the list of code pages that still need to be implemented:

- ✅ Green checkmarks indicate that the code page is **completed** and usable in the project.
- 🚩 Red flags mean we need **help verifying** that the code page is correct.

We appreciate your help in expanding support for these code pages!


| Page | Encoding Name                         | Complete |
|------|---------------------------------------|----------|
| 0    | PC437: USA, Standard Europe           | ✅      |
| 1    | Katakana                              | 🚩       |
| 2    | PC850: Multilingual                   | ✅      |
| 3    | PC860: Portuguese                     | ✅      |
| 4    | PC863: Canadian-French                | ✅      |
| 5    | PC865: Nordic                         | ✅      |
| 6    | Hiragana                              | [ ]      |
| 7    | One-pass printing Kanji characters    | [ ]      |
| 8    | One-pass printing Kanji characters    | [ ]      |
| 11   | PC851: Greek                          | ✅      |
| 12   | PC853: Turkish                        | ✅      |
| 13   | PC857: Turkish                        | ✅      |
| 14   | PC737: Greek                          | [ ]      |
| 15   | ISO8859-7: Greek                      | [ ]      |
| 16   | WPC1252                               | [ ]      |
| 17   | PC866: Cyrillic #2                    | [ ]      |
| 18   | PC852: Latin 2                        | [ ]      |
| 19   | PC858: Euro                           | [ ]      |
| 20   | Thai Character Code 42                | [ ]      |
| 21   | Thai Character Code 11                | [ ]      |
| 22   | Thai Character Code 13                | [ ]      |
| 23   | Thai Character Code 14                | [ ]      |
| 24   | Thai Character Code 16                | [ ]      |
| 25   | Thai Character Code 17                | [ ]      |
| 26   | Thai Character Code 18                | [ ]      |
| 30   | TCVN-3: Vietnamese                    | [ ]      |
| 31   | TCVN-3: Vietnamese                    | [ ]      |
| 32   | PC720: Arabic                         | [ ]      |
| 33   | WPC775: Baltic Rim                    | [ ]      |
| 34   | PC855: Cyrillic                       | [ ]      |
| 35   | PC861: Icelandic                      | [ ]      |
| 36   | PC862: Hebrew                         | [ ]      |
| 37   | PC864: Arabic                         | [ ]      |
| 38   | PC869: Greek                          | [ ]      |
| 39   | ISO8859-2: Latin 2                    | [ ]      |
| 40   | ISO8859-15: Latin 9                   | [ ]      |
| 41   | PC1098: Farsi                         | [ ]      |
| 42   | PC1118: Lithuanian                    | [ ]      |
| 43   | PC1119: Lithuanian                    | [ ]      |
| 44   | PC1125: Ukrainian                     | [ ]      |
| 45   | WPC1250: Latin 2                      | [ ]      |
| 46   | WPC1251: Cyrillic                     | [ ]      |
| 47   | WPC1253: Greek                        | [ ]      |
| 48   | WPC1254: Turkish                      | [ ]      |
| 49   | WPC1255: Hebrew                       | [ ]      |
| 50   | WPC1256: Arabic                       | [ ]      |
| 51   | WPC1257: Baltic Rim                   | [ ]      |
| 52   | WPC1258: Vietnamese                   | [ ]      |
| 53   | KZ-1048: Kazakhstan                   | [ ]      |
| 66   | Devanagari                            | [ ]      |
| 67   | Bengali                               | [ ]      |
| 68   | Tamil                                 | [ ]      |
| 69   | Telugu                                | [ ]      |
| 70   | Assamese                              | [ ]      |
| 71   | Oriya                                 | [ ]      |
| 72   | Kannada                               | [ ]      |
| 73   | Malayalam                             | [ ]      |
| 74   | Gujarati                              | [ ]      |
| 75   | Punjabi                               | [ ]      |
| 82   | Marathi                               | [ ]      |
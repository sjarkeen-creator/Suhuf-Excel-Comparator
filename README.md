# Suhuf Excel Comparator

**[Open the tool online | تشغيل الأداة مباشرة | Aracı çevrimiçi aç](https://sjarkeen-creator.github.io/Suhuf-Excel-Comparator/)**

A free, experimental browser-based spreadsheet comparison tool by Suhuf Printing & Publishing (Suhuf Matbaa Yayınevi).

## Getting started

Download [index.html](index.html) and open it in a modern browser. No installation, server or API key is required.

1. Select the original and revised spreadsheets.
2. Choose either all-sheet comparison or selected-sheet comparison.
3. Optionally ignore extra whitespace or letter case.
4. Compare the files and export the results as diff_report.xlsx.

## Features

- Compare all worksheets cell by cell, including added or missing worksheets.
- Compare selected worksheets by row position or a shared key column.
- Identify changed values, added and removed rows, and unmatched columns.
- Flag blank and duplicate matching keys; duplicates are matched in order of occurrence.
- Read Excel workbooks and CSV files.
- Export a complete Excel report; the on-screen preview displays up to 1,000 rows per result category.
- Arabic, Turkish and English interface.
- Local browser processing, designed to work offline.

## Limitations and security

This is a data comparison tool, not a complete workbook audit. Formatting, macros and other workbook metadata are outside its scope. All-sheet mode compares formula expressions rather than recalculating them. Review results when matching keys are duplicated or missing. Large files may be constrained by browser memory.

The bundled SheetJS CE dependency has been updated to 0.20.3. The upstream license and copyright notice are included in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). Use only trusted spreadsheets; this update is not a comprehensive security audit. This experimental release is not certified for production use.

## Contributing

Bug reports, synthetic test cases, translations and pull requests are welcome. Never upload confidential spreadsheets or customer data in issues or contributions.

## License

Application code: [MIT](LICENSE). SUHUF logos are excluded from the software license. Bundled SheetJS CE 0.20.3 is separately licensed under Apache-2.0; see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Copyright © 2026 Suhuf Matbaa Yayınevi.

## العربية

أداة مجانية لمقارنة ملفات إكسل واكتشاف الاختلافات وتصدير تقرير، تعمل محلياً في المتصفح.

## Türkçe

Excel dosyalarını karşılaştıran, farkları gösteren ve rapor oluşturan ücretsiz, tarayıcıda yerel çalışan araç.

## Screenshot

![Suhuf-Excel-Comparator interface](ChatGPT%20Image%20Dec%2022%2C%202026%2C%2008_07_44%20PM.png)

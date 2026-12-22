---
"turbosheet": minor
---

CSV: `maxCols` read option (`parseCsv`, `csvRows`, `CsvParser`), as `readXlsx` and `xlsxRows` have. A row with more fields throws `CsvError` `TOO_MANY_COLUMNS` at the first one too many, before the rest of the row is read. Unset or 0: no limit, as before.

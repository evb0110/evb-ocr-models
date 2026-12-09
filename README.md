# EVB Viewer Custom OCR Models

Custom-trained Tesseract 5 LSTM (`float32`) models for [EVB Viewer](https://github.com/evb0110/evb-viewer), pinned by exact commit SHA and SHA-256 digest in EVB Viewer's OCR language registry.

## `syr.traineddata` (Classical Syriac v4)

- **Precision:** `float32` LSTM (`[1,48,0,1 Ct3,3,16 Mp3,3 Lfys64 Lfx96 Lrx96 Lfx512 O1c136]`), minimal word DAWG (`tiny.lstm-word-dawg`)
- **Size:** `11,806,414` bytes (`11.26 MiB`)
- **SHA-256:** `7b8c7e805167d7a01969171e631db8af2b9629ac3fc742d4b28ebc8277a915fa`
- **Scripts & Diacritics:** Estrangela, West Syriac (Serto), and East Syriac (Madnhaya), preserving full Western & Eastern vocalization, Qushshaya (`U+0741`), Rukkakha (`U+0742`), Seyame (`U+0308`), and Linea Occultans (`U+0747`/`U+0748`).
- **Training Corpus:** `37,272` verified lines (`13,761` real historical scan lines across 14 editions/presses + `23,511` 40-font multi-degradation synthetic lines using Beth Mardutho Meltho, SIL Idiqlat, and Noto Sans Syriac fonts), 100% disjoint from evaluation books.
- **Benchmarks:**
  - 4 unseen historical Syriac books (`358` lines, `--psm 13`): `1.27%` Cons CER / `4.65%` Cons WER / `2.71%` Full CER (all dots/vowels) / `13.72%` Full WER (vs 2017 `tessdata_best` baseline `4.77%` / `20.71%` / `19.67%` / `72.04%`).
  - EVB Viewer `evb-tesseract.wasm` 4-page Noto Sans Syriac CI suite: `0.06%` CER / `0.32%` WER (vs baseline `1.27%` / `5.99%`).

## License

Fine-tuned from Apache-2.0 Tesseract `tessdata_best/syr.traineddata`. Released under the Apache License, Version 2.0.

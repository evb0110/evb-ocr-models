# EVB Viewer Custom OCR Models

Custom-trained Tesseract 5 LSTM (`float32`) models for [EVB Viewer](https://github.com/evb0110/evb-viewer), pinned by exact commit SHA and SHA-256 digest in EVB Viewer's OCR language registry.

## `syr.traineddata` (Classical Syriac v5)

- **Precision:** `float32` LSTM (`[1,48,0,1 Ct3,3,16 Mp3,3 Lfys64 Lfx96 Lrx96 Lfx512 O1c136]`), minimal word DAWG (`tiny.lstm-word-dawg`)
- **Size:** `11,806,414` bytes (`11.26 MiB`)
- **SHA-256:** `a879236f159c5b83363de165b3a7023ddd795d71e144fb1cedf55d5f6a2b751e`
- **Scripts & Diacritics:** Estrangela, West Syriac (Serto, including 17th–18th c. wide European Serto presses), East Syriac (Madnhaya), and best-effort Syriac manuscripts, preserving full Western & Eastern vocalization, Qushshaya (`U+0741`), Rukkakha (`U+0742`), Seyame (`U+0308`), Linea Occultans (`U+0747`/`U+0748`), and Final Semkath (`U+0724`).
- **Training Corpus:** `88,164` leak-scrubbed lines (`25,968` real historical print scan lines across 26+ presses 1657–1996 + `18,550` CC-BY-4.0 Zenodo manuscript lines balanced at `7,500` weighted + `43,920` 46-font multi-degradation synthetic lines), trained for `480,000` iterations across 5 decaying-LR stages (`2e-4 -> 1e-4 -> 4e-5 -> 1.5e-5 -> 6e-6`), 100% disjoint from evaluation sets (`1,815` eval-overlapping/variant/gutter lines scrubbed).
- **Benchmarks (vs V4 float32 / 2017 `tessdata_best`):**
  - 4 legacy unseen historical Syriac books (`358` lines): `1.11%` Cons CER / `3.46%` Cons WER / `2.82%` Full CER (vs V4 `1.27%` / `4.65%` / `2.71%`; baseline `4.77%` / `20.71%` / `19.67%`).
  - Official 5-page held-out Mosul 1891 vocalized East Syriac Peshitta (`128` lines): `0.76%` Cons CER / `3.35%` Cons WER / `3.83%` Full CER (vs V4 `6.44%` / `19.30%` / `11.16%`).
  - Bedjan Isaac of Nineveh East Syriac (`100` lines): `0.19%` Cons CER / `0.71%` Cons WER (vs V4 `0.96%` / `4.58%`).
  - Zero-shot 1799 Oxford Clarendon Press Serto (`eval_white_acts_1799` p. 16): `8.12%` Cons CER / `37.84%` Cons WER (vs V4 `14.10%` / `59.46%`).
  - Held-out medieval manuscripts: Vienna 2024 Serto 1545 `13.23%` Cons CER (vs V4 `88.47%`), Vienna 2025 St Mark's MS 36 `10.09%` Cons CER (vs V4 `76.16%`).
  - Diacritic F1: West vowels `97.7%`, East vowels `96.9%`, Qushshaya/Rukkakha `96.0%`, Linea/dots `90.1%`, Seyame `86.6%` (all higher than V4).
  - EVB Viewer `evb-tesseract.wasm` 4-page Noto Sans Syriac CI suite: **`0.03%` mean CER** (`0.0000`, `0.0012`, `0.0000`, `0.0000`).

## License

Fine-tuned from Apache-2.0 Tesseract `tessdata_best/syr.traineddata`. Released under the Apache License, Version 2.0.

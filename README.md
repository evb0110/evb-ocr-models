# EVB Viewer OCR Models (Native float32)

Pinned Tesseract 5 LSTM models for [EVB Viewer](https://github.com/evb0110/evb-viewer), stored with native IEEE 754 `float32` weight matrices (Tesseract's no-`kDoubleFlag` matrix layout) for bit-identical inference under `FAST_FLOAT=ON` while cutting raw model size by 30.6% (143.5 MB across all 38 models).

## Apache-2.0 §4(b) Modification Notice

LSTM weights re-encoded from float64 to float32 (round to nearest even) by `evb-viewer/scripts/convertTraineddataFloat32.ts`; all other components (DAWGs, unicharsets, recoders, configs, version strings, and recognizer tails) are byte-identical to their pinned upstream sources.

## Reader Requirement

These models require a Tesseract build compiled with `FAST_FLOAT=OFF`, or EVB Viewer's `evb-tesseract.wasm` >= `5.5.3-r4` (`scripts/patches/tesseract-5.5.3-float32-weights.patch`).

## Model Inventory

| Path | Code | Source | Source SHA-256 | Output SHA-256 | Bytes |
|---|---|---|---|---|---:|
| `ara.traineddata` | `ara` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `ab9d157d8e38ca00e7e39c7d5363a5239e053f5b0dbdb3167dde9d8124335896` | `165d91abdc9af5525fe481fc73de964a6504efb4ecf509e34559bcafe5fa1bf2` | 6812976 |
| `bul.traineddata` | `bul` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `87322f07ae023d0f61d3c12507f6f1ed22411c00f1b2e722d2e13b723584fad1` | `ca53746be89979bed7dbfbb0d04fb387e9fbd55114211f3b7adcfc3a9efdd3db` | 5118729 |
| `ces.traineddata` | `ces` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `d821773116d3c4e0360ea750066436c60ae45af02c39da3a840a543d761b3f41` | `91cdb758203d6a78a368f90cd2e3d095675e6bbe9f3dd0b07e830db82c05beac` | 7148368 |
| `dan.traineddata` | `dan` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `28901bf4b58a657b511fddafce4ce245a1f21c5ee075734b479d01ab8d4cb6a5` | `0bd6e68729d3907b20b743d56fa1a390a9c90b2e3211f3d640c9f03ce8055868` | 6019938 |
| `deu.traineddata` | `deu` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `8407331d6aa0229dc927685c01a7938fc5a641d1a9524f74838cdac599f0d06e` | `c0b5a7619f4ae1d60c47cf7a4c1d1bb1e4daeedeab12739a877145c265027ed2` | 4868697 |
| `ell.traineddata` | `ell` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `288b4ea00bab450cf39893d22f04a2835a8469b673b5b20dcb39b159d1bbc9b8` | `56b49437dc77d21a1d0c52ecb3f6d7021bea1a267fe2a1d5c06039a40db38c25` | 5032797 |
| `eng.traineddata` | `eng` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `8280aed0782fe27257a68ea10fe7ef324ca0f8d85bd2fd145d1c2b560bcb66ba` | `57379f36691b9e26be57bdf14b2e5543636f96d78ce7c361d4075135e6425e01` | 9556501 |
| `fin.traineddata` | `fin` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `96745dd0900fe997541516863d859616df6120430db546424feae72923828423` | `282701b41fd6cf9f554c68cbc638b2068bdf2b5b23b87e0e714e60576bb40ce7` | 10641015 |
| `fra.traineddata` | `fra` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `907743d98915c91a3906dfbf6e48b97598346698fe53aaa797e1a064ffcac913` | `ebd7447cfc68419c419a1040465c79797341eb16afb9b2da600d88aa53311ff4` | 2407197 |
| `grc.traineddata` | `grc` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `dfc9bda286cd9d8755b1832e5731a5425d1cf0803393a5fa6dee078466178cf1` | `ca79f8778803aab7c295c956055673ae4ffcbba7996331cb533c4c3e3f64a05e` | 3489250 |
| `heb.traineddata` | `heb` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `dbaa827aea6bc21215638447f17783a1004987c2d0bf5573d111fee397abdae5` | `9943e9ad46631390e8a670e6e85103004dcf7d73b812705f4b31ccb726846d41` | 2193201 |
| `hrv.traineddata` | `hrv` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `a46566f0a1442502028bc0c35f043bc1780cc80e8567ec1b1df13d685c47215e` | `171831fe60eeaff845040e026bb7bc37d51701f29d89b00ae28831264582d55b` | 7449520 |
| `hun.traineddata` | `hun` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `08786ad5fe25d502d1cfcdf606ba215f320409a1630109582fa1a38d93b3e32d` | `9707ffa08435faf394963f45888d01e2bc55135f3eaaa4fe8ab2600495f10e4c` | 8616821 |
| `ind.traineddata` | `ind` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `1f6596041ffb4cd5094e5f98764db43cfde04edb8f02b988f90ebc1353ac73b8` | `eca02faa1d803ad91822f33c774863aa6d8b814b09f71c2ee8b39866cf440df7` | 4540042 |
| `isl.traineddata` | `isl` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `b4bf195ce73fa9098ccdf7b8b25ffb7cfb1395346bb3fa1355c40d4bc9e6792a` | `d8d1b55b8878321f52d2a63eb529d8a50599d8550bd9e25cf08851dc3e6277b6` | 5732832 |
| `ita.traineddata` | `ita` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `8df9c89176fb93f56bf4b2d4ede04c01c1f31d4b7697fbd76cc336df700f3f38` | `5b53667190ca548f28ab83b8f5964926aef113fcb8f8226bee50eaa04972cc2b` | 5573871 |
| `ita_old.traineddata` | `ita_old` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `6bba512704bc5417462435f7c98f6b2be86457d544bbb09c7f9ab5caef955b5d` | `5e538884a2bef4b69c67d23787ec479b0c387c661811ef3247f149c40ba51d2b` | 6087787 |
| `kat.traineddata` | `kat` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `557f48b753fdbbee2c77d83bae2542af249f915be6cf80883892a579ea2a81db` | `229362ee4a714004d9c45f20b4258c00146dcf46a754806c75acc406d3e737d7` | 3358372 |
| `kmr.traineddata` | `kmr` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `6017f6284e6771419f85a72218a2e84c5c6c19a4ed0ef27286cd637981293b76` | `430a85f625684fc25347333a15b55c27898f3dc5ad04e63093c51428d377de55` | 6396660 |
| `lat.traineddata` | `lat_dictionary` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `60054dd32ac03ebd9b4f87d0665bd491a7ffe0d3ee99ceb91aefaf348b65e94f` | `45628fdcfc5ca19390d7103b36dc280cd24c13f9cca910e8e0872911ee2673a1` | 5968481 |
| `lav.traineddata` | `lav` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `fc5b602bc21987e09468f9ec5baaef1d1a29e26eb334545531294a0af9407c69` | `b24606f3ac256b61377d77a1484a0190b706f1affda8b149788c2d11e23b1993` | 4020257 |
| `lit.traineddata` | `lit` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `7d47a118f60509408e1dae2dd967d7c553a770e57390fedf8e7af07a192fefe3` | `153110a43d029008daa7cbd429ff20e1c3caae6c30a62db02b75d348dba01ad7` | 6503696 |
| `nld.traineddata` | `nld` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `92e7a1ad4bf8082e268de57c7823316ec024935702c6ed2a1e473b3a071aa733` | `3f90d9b36ff57126f5df4019d5db809f6b17b0e7e3d2ec4852ceb3c882b042eb` | 7272728 |
| `nor.traineddata` | `nor` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `451d52ba1559aa1aecf163ccbfdeced2b9605fbd49480f5e8a53ace29b9eb0e7` | `94dab451822b42a9201752bb0d032574acb506661686011c28e7ccfdeb4ec1d1` | 8482597 |
| `pol.traineddata` | `pol` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `e80cc4cefbdface06e9223f43f089556b9dcf104020fbc0a200f6863c57d4405` | `f0930c56f509e9f6a56abbcb293691cbf7b81abf52c56d447c281ad656e9c0fd` | 8222183 |
| `por.traineddata` | `por` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `711de9dbb8052067bd42f16b9119967f30bada80d57e2ef24f65d09f531adb04` | `779e27821024d347bebf69e0ba4fb5297e22be8355f1e284b4a12d3723d1833c` | 4870175 |
| `ron.traineddata` | `ron` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `93588d7e59a28fad7920db07767345438ee5eeefa3c5f20541dfb9ad083a6d2e` | `b4303ec26d196ad2ff2d501dcdc8df1056d3a7a16066bf3594487ccc89b14dd3` | 5843691 |
| `rus.traineddata` | `rus` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `b617eb6830ffabaaa795dd87ea7fd251adfe9cf0efe05eb9a2e8128b7728d6b6` | `c7f331e29ecefa372f1d6f317123808ee24512ffb1c422c043f3c68be29b9ac7` | 9430988 |
| `script/Latin.traineddata` | `lat` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `cf7216998bf7f363f18e3def04cc6b28ae954d2a5a3bdad09f743c9d3538ef35` | `1205c637c8fa17911ed1fe77b7318844f39903c62a2a6eca693672e4e00d6e99` | 95166853 |
| `slk.traineddata` | `slk` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `3553e335f64408412c8741fec19e443b5fda81d88abe59aa1401cba4e8825bed` | `d17b169c55af3ceefad1222d05b1f88e7f51b734c0bad5c978f52c5dc661a74f` | 7776328 |
| `spa.traineddata` | `spa` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `e2c1ffdad8b30f26c45d4017a9183d3a7f9aa69e59918be4f88b126fac99ab2c` | `a495cd40dbcc7552a89f76744edc1dae3e8ab92635be561dbc787ee9bb06fe2a` | 7732243 |
| `sqi.traineddata` | `sqi` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `42fa3ff84e1684b8989423d53c9f7d4fb8adaa65a54a3d87f9d259228d01226c` | `9d09a17ff8d01de6d650c984a29f5456c124283b01c0373a6e6415de483b95a7` | 3112902 |
| `srp.traineddata` | `srp` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `b090f9bb22366d9b4b0cb6baa2136c4f75e992ddba01ecb78240896e359e4072` | `7c299fe4a6e337e2f1ee9eca17f736e7a451652370c71633461727e4fcc3ad89` | 5606107 |
| `swe.traineddata` | `swe` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `360303308aa5d4a912ac3b3637691152b7532d9bd6e960639db1affb83db7ea9` | `c97ff410d2a199e48ef69246feab34abb37bac0820b332595d77af21a27b43ef` | 8506073 |
| `syr.traineddata` | `syr` | `evb-ocr-models@108fa38d9944c179ed869550d51dc0e404773ad3` | `a879236f159c5b83363de165b3a7023ddd795d71e144fb1cedf55d5f6a2b751e` | `1c7792054c35bf0885e9b069128446db5524fe67731faf9e845b1be1a9223794` | 5911014 |
| `tur.traineddata` | `tur` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `e0c3338dc17503dc7d335a507c9ae01b2b46cfd07561171e1e1ac55d85e8e438` | `5ffd92aa068e268580486976473e42cf973b389213d3a41e1891da40cc4365e1` | 5861541 |
| `ukr.traineddata` | `ukr` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `1277f6e3b6f707063a92d40e7678e7f57154e8414e328e340be9ee9275eea9c8` | `b33ad3a16eb7826fa986a6ee4c293aa8cae2b5a2b085a6c7b08c912e7742aaa0` | 7136277 |
| `vie.traineddata` | `vie` | `tessdata_best@e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | `b6b49293d95d0b6dbd8780174627e82c75be957b6f4ed9862155540d6b00bb45` | `3c11703bd19593f323022570fc832a3ec009614cde36fdf952840b5c07a75853` | 6267234 |

## `syr.traineddata` (Classical Syriac v5)

- **Precision:** native `float32` LSTM (`[1,48,0,1 Ct3,3,16 Mp3,3 Lfys64 Lfx96 Lrx96 Lfx512 O1c136]`), minimal word DAWG (`tiny.lstm-word-dawg`)
- **Size:** `5,911,014` bytes (re-encoded losslessly from v5 `11,806,414`-byte float64 container, whose weights were already exact float32 values)
- **Scripts & Diacritics:** Estrangela, West Syriac (Serto, including 17th–18th c. wide European Serto presses), East Syriac (Madnhaya), and best-effort Syriac manuscripts, preserving full Western & Eastern vocalization, Qushshaya (`U+0741`), Rukkakha (`U+0742`), Seyame (`U+0308`), Linea Occultans (`U+0747`/`U+0748`), and Final Semkath (`U+0724`).
- **Training Corpus:** `88,164` leak-scrubbed lines (`25,968` real historical print scan lines across 26+ presses 1657–1996 + `18,550` CC-BY-4.0 Zenodo manuscript lines balanced at `7,500` weighted + `43,920` 46-font multi-degradation synthetic lines), trained for `480,000` iterations across 5 decaying-LR stages (`2e-4 -> 1e-4 -> 4e-5 -> 1.5e-5 -> 6e-6`), 100% disjoint from evaluation sets (`1,815` eval-overlapping/variant/gutter lines scrubbed).
- **Benchmarks (vs V4 float32 / 2017 `tessdata_best`):**
  - 4 legacy unseen historical Syriac books (`358` lines): `1.11%` Cons CER / `3.46%` Cons WER / `2.82%` Full CER (vs V4 `1.27%` / `4.65%` / `2.71%`; baseline `4.77%` / `20.71%` / `19.67%`).
  - Official 5-page held-out Mosul 1891 vocalized East Syriac Peshitta (`128` lines): `0.76%` Cons CER / `3.35%` Cons WER / `3.83%` Full CER (vs V4 `6.44%` / `19.30%` / `11.16%`).
  - Bedjan Isaac of Nineveh East Syriac (`100` lines): `0.19%` Cons CER / `0.71%` Cons WER (vs V4 `0.96%` / `4.58%`).
  - Zero-shot 1799 Oxford Clarendon Press Serto (`eval_white_acts_1799` p. 16): `8.12%` Cons CER / `37.84%` Cons WER (vs V4 `14.10%` / `59.46%`).
  - Held-out medieval manuscripts: Vienna 2024 Serto 1545 `13.23%` Cons CER (vs V4 `88.47%`), Vienna 2025 St Mark's MS 36 `10.09%` Cons CER (vs V4 `76.16%`).
  - Diacritic F1: West vowels `97.7%`, East vowels `96.9%`, Qushshaya/Rukkakha `96.0%`, Linea/dots `90.1%`, Seyame `86.6%`.
  - EVB Viewer `evb-tesseract.wasm` 4-page Noto Sans Syriac CI suite: `0.03%` mean CER (`0.0000`, `0.0012`, `0.0000`, `0.0000`).

## License

Derived from Apache-2.0 Tesseract `tessdata_best` models. Released under the Apache License, Version 2.0.

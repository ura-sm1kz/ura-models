# ura-models

Модели для приложения УРА, которые скачиваются по кнопке (в APK не входят).

## silero-v5-cis-1 — озвучка текста («Текст → Голос»)

Silero TTS `v5_cis_base_nostress` (Silero Team, лицензия MIT — файл LICENSE), переведённая в ONNX для onnxruntime:
`front.onnx` (текст → длительности и признаки), `back_fp16.onnx` (признаки → спектр, веса fp16; int8 давал металлический призвук), `istft.onnx`
(спектр → звук 48 кГц), `meta.json` (символы, голоса). Файлы лежат в Releases, тег `silero-v5-cis-1`.

| файл | байт | sha256 |
|---|---|---|
| front.onnx | 19824090 | 7baba29fafb657d00c44e88c70113c4c69d08803e4ff7bc26256d74c4fcd1e73 |
| back_fp16.onnx | 35424433 | 6238e722eadb59f4a39ce948d2aab9f824fa4ac72df452b56e095798372b477c |
| istft.onnx | 51014 | b3994b4a10745f8d8e5498c9fbacadf8c0d2ccb835086ccfee55a83c85c98676 |
| meta.json | 2600 | 0fc3dcbb8a329a4facb437a3a39b861029386bfe04e4aeb46e0db2842fee6887 |

Исходная модель: https://github.com/snakers4/silero-models

## vosk-ru-streaming-1 — 🎤 «Скажите, что нужно» (распознавание речи потоком)

Vosk Small Russian Model, streaming version 0.54 (Zipformer2, Alpha Cephei, лицензия Apache 2.0 — файл
`LICENSE-vosk-apache-2.0.txt`), файлы без изменений из https://huggingface.co/alphacep/vosk-model-small-streaming-ru
(`am-onnx/encoder.int8.onnx`, `am-onnx/decoder.onnx`, `am-onnx/joiner.int8.onnx`, `lang/tokens.txt`). Работает через
sherpa-onnx (k2-fsa, Apache 2.0). Файлы лежат в Releases, тег `vosk-ru-streaming-1`.

| файл | байт | sha256 |
|---|---|---|
| encoder.int8.onnx | 26214060 | e0db705e94ec35d803b1df4f40cda23d064e1142977c80ab288430b109777a9d |
| decoder.onnx | 2093080 | 89b3088a9e20e1ef7f2e85ce1a3478afe6a9c4ac57369cabcc4beb8e95328ea0 |
| joiner.int8.onnx | 259417 | b55784b071ab7512eab4c7c44e4f5478284ef33c83562cc6a249b972515a31e5 |
| tokens.txt | 6388 | 93bbbc0bae6b78c0bbb743d4aa9fded3bb5ff3aac5f0200e3a769a5a05e0fdf6 |

## supertonic-3-int8-1 — новые голоса «Текст → Голос» (русский)

Supertonic 3 (Supertone Inc.), сжатая до int8 авторами sherpa-onnx (k2-fsa). **Лицензия модели — BigScience Open RAIL-M**
(файл `LICENSE-supertonic-OpenRAIL-M.txt`, лежит и внутри архива), кода — MIT (`LICENSE-supertonic-code-MIT.txt`). Что изменено — `NOTICE-supertonic.txt`.
**Запреты лицензии (пункт 5 и Приложение A) обязательны для каждого, кто скачал модель:** нельзя обманывать во вред, травить людей, выдавать себя
за другого без его согласия, давать медицинские советы, публиковать без пометки «сделано машиной» и другое — полный список в лицензии.
*The model is subject to the use restrictions of Open RAIL-M, paragraph 5 and Attachment A.*

Файл лежит в Releases, тег `supertonic-3-int8-1`.

| файл | байт | sha256 |
|---|---|---|
| supertonic-3-int8.zip | 124028970 | f68d80ba9915b2ae40aa1eed852fa49db157fb190e372263503291f8c94da054 |

Исходная модель: https://huggingface.co/Supertone/supertonic-3

## nvidia-kk-ru-int8-1 — казахская и смешанная речь → текст

- **Модель:** STT Kk-Ru FastConformer Hybrid Large. **Автор — NVIDIA:** https://huggingface.co/nvidia/stt_kk_ru_fastconformer_hybrid_large
- **Перевод в ONNX — OpenVoiceOS:** https://huggingface.co/OpenVoiceOS/stt_kk_ru_fastconformer_hybrid_large_onnx
- **Лицензия — CC BY 4.0:** https://creativecommons.org/licenses/by/4.0/ (полный текст — `LICENSE-CC-BY-4.0.txt`)
- **Что изменено.** OpenVoiceOS: взята ветка CTC, модель переведена в ONNX, веса сжаты до int8. УРА: веса не менялись; в файл модели добавлены
  описания (metadata), которые нужны sherpa-onnx, список знаков записан в виде `tokens.txt`.
- NVIDIA и OpenVoiceOS приложение УРА не проверяли и не одобряли. На чём обучена — `NOTICE-nvidia-kk-ru.txt`.

*Model by NVIDIA, ONNX export and int8 quantization by OpenVoiceOS, CC BY 4.0. Changes by URA: weights unchanged; metadata for sherpa-onnx added,
vocabulary rewritten as tokens.txt. No endorsement implied.*

Работает через sherpa-onnx (k2-fsa, Apache 2.0). Файлы лежат в Releases, тег `nvidia-kk-ru-int8-1`.

| файл | байт | sha256 |
|---|---|---|
| nvidia-kk-ru.int8.onnx | 131741569 | 3cd7511f870338dbc36c12778c86ded52cb64f7e7fb72934721848a70a716fd4 |
| nvidia-kk-ru.tokens.txt | 15366 | d296e1a77da9cfd3934dff6bd496b4e5f03850c18a9c528ada96fc749b2b3599 |

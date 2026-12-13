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

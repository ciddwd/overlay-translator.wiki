# 模型下载失败怎么办？
# What if a model download fails?

模型下载失败或超时时，可以尝试以下方法。

If a model download fails or times out, try the following steps.

## 更换网络 / Change Networks

1. 推荐先在无代理的情况下下载。如果此前开启过代理，请尝试关闭代理、重启手机，再保持无代理状态下载。
2. 切换 Wi-Fi 或移动网络后重试。无代理仍无法下载时，再尝试使用代理。
3. 如果另一台设备能正常下载模型，可以连接它的热点后重试。
4. 如果手机能通过浏览器下载到压缩包，返回应用后重试，通常可以下载成功。

<!-- -->

1. Try downloading without a proxy first. If you previously enabled a proxy, turn it off, restart your phone, and retry with the proxy disabled.
2. Switch between Wi-Fi and mobile data, then retry. If downloading without a proxy still fails, try using one.
3. If another device can download the model, connect to its hotspot and retry.
4. If your phone can download the archive through a browser, retrying in the app will usually succeed.

## 更换下载源 / Change Download Source

PaddleOCR、日漫 OCR、Sakura 和 Hy-MT2 可在「设置 → 网络」切换模型下载源，再重新下载。也可以从下面的地址下载所需文件，使用「本地导入」。

For PaddleOCR, Manga OCR, Sakura, and Hy-MT2, change the model download source in **Settings → Network** and retry. You can also download the required files below and use **Local import**.

## 翻译模型下载 / Translation Model Downloads

保留下载文件的原文件名，在对应模型的设置中导入。每个模型选择一个下载地址即可。

Keep the original filename and import the file in the corresponding model’s settings. Choose either download source for each model.

**Hy-MT2-1.8B（Q4_K_M）：**

- [下载 / Download — Hugging Face](https://huggingface.co/tencent/Hy-MT2-1.8B-GGUF/resolve/main/Hy-MT2-1.8B-Q4_K_M.gguf)
- [镜像下载 / Mirror Download](https://hf-mirror.com/tencent/Hy-MT2-1.8B-GGUF/resolve/main/Hy-MT2-1.8B-Q4_K_M.gguf)

**Sakura-1.5B Qwen2.5（Q5KS）：**

- [下载 / Download — Hugging Face](https://huggingface.co/shing3232/Sakura-1.5B-Qwen2.5-v1.0-GGUF-IMX/resolve/main/sakura-1.5b-qwen2.5-v1.0-Q5KS.gguf)
- [镜像下载 / Mirror Download](https://hf-mirror.com/shing3232/Sakura-1.5B-Qwen2.5-v1.0-GGUF-IMX/resolve/main/sakura-1.5b-qwen2.5-v1.0-Q5KS.gguf)

## OCR 模型下载 / OCR Model Downloads

### PaddleOCR

每个版本需要下载以下三个文件。检测模型和识别模型下载时都叫 `inference.onnx`，请分别重命名为 `det.onnx`、`rec.onnx`。配置文件保留 `inference.yml`，在应用中选好对应版本后，一次选择三个文件导入。

Download all three files for your selected version. Both model files are named `inference.onnx`; rename the detection model to `det.onnx` and the recognition model to `rec.onnx`. Keep `inference.yml` unchanged. Select the matching version in the app, then import all three files together.

**PP-OCRv5 mobile：**

- [检测模型 / Detection Model → det.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx/resolve/e6f4fa85f00e168c862bc462aebca69eef9b3d3d/inference.onnx)
- [识别模型 / Recognition Model → rec.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_rec_onnx/resolve/ed152b8b495f84de93cda5709d768548a9127622/inference.onnx)
- [配置文件 / Configuration — inference.yml](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_rec_onnx/resolve/ed152b8b495f84de93cda5709d768548a9127622/inference.yml)

**PP-OCRv5 韩文 / Korean：**

- [检测模型 / Detection Model → det.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx/resolve/e6f4fa85f00e168c862bc462aebca69eef9b3d3d/inference.onnx)
- [识别模型 / Recognition Model → rec.onnx](https://huggingface.co/PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx/resolve/5c6f574b8e2230adf4287b33e736d71b9fabd28e/inference.onnx)
- [配置文件 / Configuration — inference.yml](https://huggingface.co/PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx/resolve/5c6f574b8e2230adf4287b33e736d71b9fabd28e/inference.yml)

**PP-OCRv6 tiny：**

- [检测模型 / Detection Model → det.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_det_onnx/resolve/main/inference.onnx)
- [识别模型 / Recognition Model → rec.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_rec_onnx/resolve/main/inference.onnx)
- [配置文件 / Configuration — inference.yml](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_rec_onnx/resolve/main/inference.yml)

**PP-OCRv6 small：**

- [检测模型 / Detection Model → det.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_det_onnx/resolve/main/inference.onnx)
- [识别模型 / Recognition Model → rec.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx/resolve/main/inference.onnx)
- [配置文件 / Configuration — inference.yml](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx/resolve/main/inference.yml)

**PP-OCRv6 medium：**

- [检测模型 / Detection Model → det.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_det_onnx/resolve/main/inference.onnx)
- [识别模型 / Recognition Model → rec.onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_rec_onnx/resolve/main/inference.onnx)
- [配置文件 / Configuration — inference.yml](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_rec_onnx/resolve/main/inference.yml)

### 日漫 OCR / Manga OCR

下载全部七个文件，保留原文件名后导入。

Download all seven files and keep their original filenames when importing.

- [encoder_model.onnx](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/encoder_model.onnx)
- [decoder_model.onnx](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/decoder_model.onnx)
- [vocab.txt](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/vocab.txt)
- [config.json](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/config.json)
- [generation_config.json](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/generation_config.json)
- [preprocessor_config.json](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/preprocessor_config.json)
- [special_tokens_map.json](https://huggingface.co/l0wgear/manga-ocr-2025-onnx/resolve/main/special_tokens_map.json)

PaddleOCR 和日漫 OCR 的链接如无法访问，可将地址中的 `huggingface.co` 替换为 `hf-mirror.com` 后重试。

If the PaddleOCR or Manga OCR links are unreachable, try replacing `huggingface.co` with `hf-mirror.com` in the URL.

## Google ML Kit 语言包 / Google ML Kit Language Packs

ML Kit 翻译语言包不支持内嵌到安装包，也不支持本地导入，只能通过网络下载，且不适用上述镜像设置。

ML Kit translation language packs cannot be bundled with the app or imported locally. They must be downloaded over the network, and the mirror settings above do not apply.

请尝试前面的网络排查方法，并保持下载页面开启。如果始终无法下载，请考虑使用 **Hy-MT2** 或**在线翻译**。

Try the network troubleshooting steps above and keep the download page open. If downloads still fail, consider **Hy-MT2** or **online translation**.

## ML Kit 已知下载问题 / Known ML Kit Download Issues

目前收到 ML Kit 翻译语言包下载问题反馈的机型：

- 荣耀 Magic5 Pro
- 荣耀 Magic7
- 荣耀 PGT-AN10
- 真我 Neo7

ML Kit translation language pack download issues have been reported on:

- HONOR Magic5 Pro
- HONOR Magic7
- HONOR PGT-AN10
- realme Neo7

已知反馈地区包括湖南、广东。暂时不能排除地区网络限制的影响；无代理下载失败时，可尝试使用代理缓解。

Reports have come from Hunan and Guangdong, China. Regional network restrictions may be a factor. If downloading without a proxy fails, using one may help.
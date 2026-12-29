# What VRCGaijin is built on

VRCGaijin uses the models and libraries below. Each keeps its own licence. The full licence texts of the libraries are in the `licenses` folder of the app.

## Models

The offline translation models for Japanese, Korean and Chinese come with the app. Everything else is downloaded the first time it is needed, from its publisher, except the language packs for offline translation, which come from this project's releases.

| What | Used for | Licence |
|---|---|---|
| [FuguMT](https://huggingface.co/staka/fugumt-ja-en) Japanese→English and [English→Japanese](https://huggingface.co/staka/fugumt-en-ja) by staka | Offline translation | [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Opus-MT](https://huggingface.co/Helsinki-NLP) Korean→English and English→Chinese by Helsinki-NLP | Offline translation | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [Opus-MT Chinese→English](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en) by Helsinki-NLP | Offline translation | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Opus-MT](https://huggingface.co/Helsinki-NLP) language packs by Helsinki-NLP: Spanish, French, German, Italian, Russian, Dutch, Turkish, Vietnamese, Indonesian, Arabic, Ukrainian, Swedish and Hebrew, each to and from English | Offline translation (optional downloads) | Apache-2.0, except [English→German](https://huggingface.co/Helsinki-NLP/opus-mt-en-de), [Russian→English](https://huggingface.co/Helsinki-NLP/opus-mt-ru-en), [English→Turkish](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-tr) and [Hebrew→English](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-he-en): CC-BY-4.0 |
| [Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) (English) and [Parakeet TDT-CTC 0.6B](https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja) (Japanese) by NVIDIA, in the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) conversions | Speech recognition | CC-BY-4.0 |
| [Whisper](https://github.com/openai/whisper) by OpenAI, in the [faster-whisper](https://github.com/SYSTRAN/faster-whisper) conversions | Speech recognition, and telling which language a sentence is in | MIT |
| [Silero VAD](https://github.com/snakers4/silero-vad) | Telling speech from other sounds | MIT |
| [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone, in the sherpa-onnx conversion | Speaking your translation | OpenRAIL-M (model; its use restrictions apply to you too), MIT (code) |
| [Kokoro v1.1-zh](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh) by hexgrad, in the sherpa-onnx conversion | Speaking your translation in Chinese | Apache-2.0 |
| [PP-OCR](https://github.com/PaddlePaddle/PaddleOCR) by PaddlePaddle, via [RapidOCR](https://github.com/RapidAI/RapidOCR) | Reading text | Apache-2.0 |

**Changes made:** the FuguMT and Opus-MT models were converted to the CTranslate2 format with 8-bit numbers, and nothing else was changed. The converted FuguMT models are shared under CC-BY-SA-4.0 as well.

## Libraries

| Library | Licence |
|---|---|
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [CTranslate2](https://github.com/OpenNMT/CTranslate2), [ONNX Runtime](https://github.com/microsoft/onnxruntime), [Sun Valley ttk theme](https://github.com/rdbende/Sun-Valley-ttk-theme), [tomlkit](https://github.com/python-poetry/tomlkit), [mss](https://github.com/BoboTiG/python-mss), [PyWinRT](https://github.com/pywinrt/pywinrt), [pydantic](https://github.com/pydantic/pydantic), [PyYAML](https://github.com/yaml/pyyaml), [pyclipper](https://github.com/fonttools/pyclipper), [urllib3](https://github.com/urllib3/urllib3), [webrtcvad](https://github.com/wiseman/py-webrtcvad) (the WebRTC code in it: BSD-3-Clause) | MIT |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), [SentencePiece](https://github.com/google/sentencepiece), [RapidOCR](https://github.com/RapidAI/RapidOCR), [OpenCV](https://github.com/opencv/opencv-python), [tokenizers](https://github.com/huggingface/tokenizers), [huggingface_hub](https://github.com/huggingface/huggingface_hub), [Requests](https://github.com/psf/requests), [anthropic](https://github.com/anthropics/anthropic-sdk-python), [flatbuffers](https://github.com/google/flatbuffers) | Apache-2.0 |
| [NumPy](https://github.com/numpy/numpy), [SoundCard](https://github.com/bastibe/SoundCard), [pyopenvr](https://github.com/cmbruns/pyopenvr), [OpenVR](https://github.com/ValveSoftware/openvr), [Shapely](https://github.com/shapely/shapely), [protobuf](https://github.com/protocolbuffers/protobuf), [OmegaConf](https://github.com/omry/omegaconf) | BSD-3-Clause |
| [Pillow](https://github.com/python-pillow/Pillow) | MIT-CMU |
| [python-osc](https://github.com/attwad/python-osc) | Unlicense |
| [certifi](https://github.com/certifi/python-certifi), [tqdm](https://github.com/tqdm/tqdm) | MPL-2.0 (tqdm: and MIT) |
| [python-zeroconf](https://github.com/python-zeroconf/python-zeroconf), [python-bidi](https://github.com/MeirKriheli/python-bidi), [GEOS](https://github.com/libgeos/geos) (inside Shapely) | LGPL |
| [Python](https://www.python.org/), [Tcl/Tk](https://www.tcl.tk/) | PSF licence, Tcl/Tk licence |

The smaller libraries these ones use have their licence texts in the `licenses` folder too.

**Not part of the app, downloaded only if you ask for it:** two files of [cuBLAS](https://pypi.org/project/nvidia-cublas-cu12/) by NVIDIA, for running Whisper on an NVIDIA graphics card. They come from NVIDIA's own package on PyPI, unchanged, under the [NVIDIA CUDA Toolkit EULA](https://docs.nvidia.com/cuda/eula/). Its text is stored beside them.

Likewise only if you ask for it, for running Whisper on an AMD or Intel graphics card: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) by the ggml authors, in the Vulkan build of [Whisper.net](https://github.com/sandrohanea/whisper.net) by Sandro Hanea, from NuGet, and OpenAI's Whisper model in [its form](https://huggingface.co/ggerganov/whisper.cpp), from Hugging Face. All three are MIT licensed and unchanged.

**The LGPL libraries** are used unchanged. Their source code is at the links above. They are separate files in the app's `_internal` folder (`zeroconf`, `bidi` and `shapely.libs`), so you can replace them with your own builds.

**The MPL libraries** are used unchanged; their source code is at the links above.

## Ideas and approaches

| What | Used for | Licence |
|---|---|---|
| [VRCT](https://github.com/misyaguziya/VRCT) (© 2023 misyaguziya) | Wrist panel placement, reading the headset's view, sharing one SteamVR connection | MIT |
| [Kikitan Translator](https://github.com/YusufOzmen01/kikitan-translator) | Reference for the voice features | MIT |

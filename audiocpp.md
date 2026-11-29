---
title: Audio.cpp 本地文字配音 (TTS) 与声音克隆使用指南
date: 2026-10-12 14:33:00
description: 自 **v4.16** 版本起，软件新增了轻量、高效的本地 TTS 后端 
---


# Audio.cpp 本地文字配音 (TTS) 与声音克隆使用指南

![](https://pvtr2.pyvideotrans.com/1791795502294_image.png)


自 **v4.16** 版本起，软件新增了轻量、高效的本地 TTS 后端和 语音识别后端 **[audio.cpp](https://github.com/0xShug0/audio.cpp)**。该后端支持多款顶尖的开源语音模型，主要用于**本地声音克隆**以及**通过参考音频进行文字配音**。

---

> [!WARNING]
> ### ⚠️ 重要权限提示（Windows 用户必读）
> 在 Windows 系统上，**请务必以“管理员身份运行”本软件**。否则在调用 audio.cpp 引擎时可能会因底层调用权限不足而报错中断。

---

## 一、下载并安装 audio.cpp 运行组件

audio.cpp 需要系统底层二进制执行文件（`audiocpp_cli`）的支持：

### 1. 自动下载（推荐）

* 软件内置了自动下载机制，首次使用时会自动下载适配当前系统的预编译包：
* Windows 如果判断存在英伟达显卡则自动下载 `cuda12.4` 版，如果不存在英伟达卡但有vulkan支持(利用vulkan可amd/intel等显卡加速)，则下载 vulkan版，若该vulkan不可用，则会再次下载 cuda12.4版，使用cpu运行，以便尽可能利用硬件加速

> 自动下载均从 huggingface.co 获取二进制文件，来自 audio.cpp 官方预编译包的搬运，至于为什么不支持从 audio.cpp官方github下载，原因是中国大陆非科学上网时，访问github要么极其缓慢，要么压根不可访问，又无可靠镜像站，而 huggingface.co 虽被墙，但国内镜像站点(hf-mirror.com)相对可靠速度也尚可。
>
> 下载地址 https://huggingface.co/mortimerme/repocollect/tree/main

下载后的二进制文件存放在`软件根目录/audio_cpp`文件夹

你也可以去 audio.cpp 官方下载最新版本的覆盖，下载地址 https://github.com/0xShug0/audio.cpp/releases

其中包含`bin-windows-x64-cuda`的zip包是cuda版本，包含`bin-windows-x64-vulkan-portable.zip`的是vulkan版本(amd/intel)

手动覆盖后请在该目录下打开终端，执行命令查看是否存在可用加速设备`./audiocpp_cli --list-devices`


* **MacOS 下载**: 
仅下载适用于 arm64 的 `bin-macos-arm64-metal.tar.gz` 包，解压到软件的`audio_cpp`目录下，你也可以手动下载后替换，或直接删掉该目录，使用 `brew`安装，具体参照 audio.cpp 官方仓库. 然后手动执行命令查看是否存在可用加速设备`./audiocpp_cli --list-devices`

* **Linux 下载**: 下载适用于  Ubuntu-x64 的   `ubuntu-x64-vulkan-portable.tar.gz` 版本，不考虑cuda版本，因环境差异大，且官方未提供cuda版本的`audiocpp_cli`文件，仅有`audiocpp_server`,并且可能缺失nvidia相关库。

若你需其他版本，可自行下载后替换，或自行编译后，将编译产物放入`audio_cpp`文件夹，注意，必须确保存在`audiocpp_cli`和`audiocpp_server`文件。然后手动执行命令查看是否存在可用加速设备`./audiocpp_cli --list-devices`

> Macos也可以自行从官方编译或 brew 方式安装，若软件判断当前环境中已安装过 audiocpp，则不再下载，而是直接使用


### 2. 手动下载与特殊配置

 [audio.cpp 官方预编译包下载地址](https://github.com/0xShug0/audio.cpp/releases)：

![](https://pvtr2.pyvideotrans.com/1791795568169_image.png)

| 操作系统 | 显卡类型 | 推荐下载版本 |
| :--- | :--- | :--- |
| **Windows** | 英伟达 (NVIDIA) 显卡 | 包含`bin-windows-x64-cuda` 的相关zip |
| **Windows** | AMD 显卡 / 核显 / 纯 CPU | `bin-windows-x64-vulkan-portale.zip` 基于vulkan加速 或 `bin-windows-x64-cpu-portable.zip`cpu版本 |
| **macOS** | Apple Silicon (M系列芯片)，不支持x64 | `bin-macos-arm64-metal.tar.gz` |
| **Linux** | 根据具体硬件环境 | `bin-ubuntu-x64-cuda` / `cpu` / `vulkan` |

**解压安装路径**：

需解压到`软件根目录/audio_cpp`（若没有该文件夹可手动新建），确保该目录下能直接看到 `audiocpp_cli.exe 和 audiocpp_server.exe`（Windows）或 `audiocpp_cli 和 audiocpp_server`（macOS/Linux）文件。

```text
软件根目录/ 	
  └── audio_cpp/
        ├── audiocpp_cli.exe (或 audiocpp_cli)
        └── ... 其他动态库文件
```

> Macos也可以自行从官方编译或 brew 方式安装，若软件判断当前环境中已安装过 audiocpp，则不再下载，而是直接使用


![](https://pvtr2.pyvideotrans.com/1791795605925_image.png)

---

## 二、配置与使用


### 功能操作说明
* **选择配音或asr模型**：下拉菜单中可选择你想使用的模型：
  > 💡 **测试注意事项**：audio.cpp 属于声音克隆引擎，测试时需要调用参考音频。软件会自动读取你之前在 **F5-TTS** 中添加的参考音频。如果提示 *“No reference audio exists”*，请先在声音克隆设置中添加至少一条参考音频再点击测试。


---

## 三、TTS配音模型介绍与支持语言

> 默认使用 **`omnivoice`**，兼容性最好且支持语言最全。
> 第一次使用时会自动下载所需模型，无需手动下载

:::details 手动下载模型方法

模型自动下载后存放到 `软件目录/models/[该模型对应文件夹名]/模型gguf文件`文件夹内。

你也可以手动下载，但注意，下载的模型格式是 .gguf 文件，需要放在对应文件夹名内，具体名称和下载地址可打开`软件目录/videotrans/voicejson/audiocpp.json`查看该模型数据。

```
"qwen3_tts": {
    "type": "tts",
    "file": "Qwen3-TTS-12Hz-1.7B-Base-GGUF/qwen3-tts-12hz-1.7b-base-q8_0_v2.gguf",
    "url": "https://huggingface.co/audio-cpp/audio.cpp-gguf/resolve/main/Qwen3-TTS-12Hz-1.7B-Base-GGUF/qwen3-tts-12hz-1.7b-base-q8_0_v2.gguf?download=true",
	"support_languages":["zh", "en", "ja", "ko", "de", "fr", "ru", "pt", "es", "it"],
    "is_reference_text": true,
    "is_language": false,
    "is_seed": false
  }

```

其中`"file":`值是`文件夹名/模型文件名`，例如`"file": "Qwen3-TTS-12Hz-1.7B-Base-GGUF/qwen3-tts-12hz-1.7b-base-q8_0_v2.gguf",`则模型文件夹为`软件目录/audio_cpp/models/Qwen3-TTS-12Hz-1.7B-Base-GGUF`

其中`"url":` 是下载地址，复制该地址到浏览器中打开，可下载 gguf 模型文件

:::

> 📌 **中文支持说明**：除 `chatterbox/irodori_tts` 外，**其余所有模型均支持中文**。

| 模型名称 | 语言支持范围 | 特点与建议 |
| :--- | :--- | :--- |
| **omnivoice**（默认） | **支持软件所有内置语言** | 综合效果最佳，支持语言最多，推荐首选 |
| **qwen3_tts** | 中文、英语、日语、韩语、德语、法语、俄语、葡萄牙语、西班牙语和意大利语 | 语义理解与语调优秀 |
| **cosyvoice3** | 中、英、日、韩、德、西、法、意、俄、**粤语 (yue)** | 阿里系列模型，中文表现及粤语极佳 |
| **fish_audio** | 支持 80+ 种主流语言 | 质量极高，多语言克隆推荐 |
| **voxcpm2** | 中、英、日、韩、德、法、俄、泰、越等 30 种语言 | 涵盖主流东南亚及欧洲多国语言 |
| **moss_tts_nano** | 中、英、德、西、法、日、意、韩、俄、阿等 19 语 | 轻量快速，适合低配置设备 |
| **moss_tts_local** | 中、英、德、西、法、日、意、韩、俄、阿等 19 语 | 重型模型质量更佳，需要更大显存内存，适合高性能显卡 |
| **confucius4_tts** | 中、英、日、韩、德、法、西、意、泰、越等 14 语 | 综合语音克隆模型 |
| **index_tts2** | 中、英、日、西、阿 | 基于 index_tts2.5，情感还原度高 |
| **breeze_tts** | 仅中文 (zh)、英文 (en) | 专注于中英文合成 |
| **dots_tts** | 仅中文 (zh)、英文 (en) | 专注于中英文合成 |
| **firered_audio** | 仅中文 (zh)、英文 (en) | 专注于中英文合成 |
| **irodori_tts** | 仅支持日语(ja)合成 | 专注日语合成 |
| **higgs_audio_tts**| 支持 80+ 种主流语言 | 泛用性高，语音表现自然 |
| **chatterbox** | 英、法、德、意、西、韩等 19 种语言（**不支持中文**） | 适合纯外语配音场景 |

---

## ASR语音转录模型说明

{
    "fun_asr_nano":{
        "url":"/FunAudioLLM/Fun-ASR-Nano-2512-GGUF/resolve/main/fun-asr-nano-2512-q8_0.gguf?download=true", #下载地址
        "file":"Fun-ASR-Nano-2512-GGUF/fun-asr-nano-2512-q8_0.gguf", # 本地模型位置
        "languages":["zh","en","ja","yue"],
        "allow_language_tag":True, # 有些模型不支持使用 language标签
        "max_tokens":1024
    },
    "qwen3_asr":{
        "url":"/audio-cpp/audio.cpp-gguf/resolve/main/Qwen3-ASR-1.7B-GGUF/qwen3-asr-1.7b-q8_0.gguf?download=true",
        "languages":["zh", "en", "yue", "ar", "de", "fr", "es", "pt", "id", "it", "ko", "ru", "th", "vi", "ja", "tr", "hi", "ms", "nl", "sv", "da", "fi", "pl", "cs", "fil", "fa", "el", "hu", "mk", "ro"],
        "allow_language_tag":True,
        "file":"Qwen3-ASR-1.7B-GGUF/qwen3-asr-1.7b-q8_0.gguf",
        "max_tokens":1024
    },
    "sense_asr":{
        "url":"/FunAudioLLM/SenseVoiceSmall-GGUF-audiocpp/resolve/main/sensevoice-small-q8-audiocpp-v1.gguf?download=true",
        "file":"SenseVoice-Small-GGUF/sensevoice-small-q8-audiocpp-v1.gguf",
        "languages":["zh", "en", "yue", "ja", "ko", "pt", "ru", "es", "it", "fr", "de", "nl", "pl", "tr", "ar", "hi", "vi", "th", "id", "ms", "fa"],
        "allow_language_tag":True,
    },
    "vibevoice_asr":{
      "url":"/audio-cpp/audio.cpp-gguf/resolve/main/VibeVoice-ASR-GGUF/vibevoice-asr-q8_0.gguf?download=true",
        "file":"VibeVoice-ASR-GGUF/vibevoice-asr-q8_0.gguf",
        "allow_language_tag":True,
        "max_tokens":1024
    },
    "moss_transcribe_diarize":{
        "url":"/audio-cpp/audio.cpp-gguf/resolve/main/MOSS-Transcribe-Diarize-GGUF/moss-transcribe-diarize-q8_0.gguf?download=true",
        "allow_language_tag":False,
        "file":"MOSS-Transcribe-Diarize-GGUF/moss-transcribe-diarize-q8_0.gguf",
        "max_tokens":1024
    },
    "parakeet_tdt":{
        "url":"/audio-cpp/audio.cpp-gguf/resolve/main/Parakeet-TDT-0.6B-v3-GGUF/parakeet-tdt-0.6b-v3-q8_0.gguf?download=true",
        "languages":["bg", "hr", "cs", "da", "nl", "en", "et", "fi", "fr", "de", "el", "hu", "it", "lv", "lt", "mt", "pl", "pt", "ro", "sk", "sl", "es", "sv", "ru", "uk"],
        "allow_language_tag":False,
        "file":"Parakeet-TDT-0.6B-v3-GGUF/parakeet-tdt-0.6b-v3-q8_0.gguf",
        "max_tokens":1024
    },
    "nemotron_asr":{
        "url":"/audio-cpp/audio.cpp-gguf/resolve/main/Nemotron-3.5-ASR-Streaming-0.6B-GGUF/nemotron-3.5-asr-streaming-0.6b-q8_0.gguf?download=true",
        "allow_language_tag":True,
        "file":"Nemotron-3.5-ASR-Streaming-0.6B-GGUF/nemotron-3.5-asr-streaming-0.6b-q8_0.gguf",
        "max_tokens":1024
    }
}

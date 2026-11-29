---
title: 免费下载pyVideoTrans视频翻译软件 
date: 2026-01-21 08:33:00
description: 免费下载 pyVideoTrans 视频翻译软件
---

# Win10/11 预打包版本下载

> [MacOS/Linux系统安装部署教程](/deply)


:::details 小额捐赠助力开源项目更新优化
	
> 如果该项目对你有帮助，请考虑小额捐助，助力开发者持续更新和维护优化

<div style="display:flex;justify-content:space-around"><img src="https://pvtr2.pyvideotrans.com/images/wx.png" width="200"><img src="https://pvtr2.pyvideotrans.com/images/alipay.png" width="200">
</div>


- **Donate via ko-fi:** https://ko-fi.com/jianchang512

:::

----

### v4.20 完整包下载(2.7G)

- 百度网盘地址: https://pan.baidu.com/s/1JgpTZIgL5Y4e9cEnx5H_Vg?pwd=1234
- huggingface.co: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.20.7z?download=true


### v4.20 补丁包下载(400MB)

> 补丁包不可单独使用，仅用于覆盖旧包, 如果版本相差较多，请直接下载完整包，勿使用补丁包。覆盖后如果闪退或报错，请下载完整包。

- 百度网盘地址: https://pan.baidu.com/s/1HLtHiL_7ed4ah0DTHggLWw?pwd=1234
- huggingface.co: https://huggingface.co/mortimerme/repocollect/resolve/main/win-PatchUpdate-v4.20.7z?download=true


----

::: details 如果新版遇到问题可继续使用上个版本(v4.19/v4.03)

**v4.19 完整包下载(2.7G)**
- 百度网盘地址: https://pan.baidu.com/s/1A9Td1PZrsgmMsBar5BCNGg?pwd=1234
- huggingface.co: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.19.7z?download=true


**v4.18 完整包下载(2.7G)**

- 百度网盘地址: https://pan.baidu.com/s/1a32u2WqH9BXbe7TM0SeK8w?pwd=1234
- huggingface.co: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.18.7z?download=true


**v4.03 完整包下载(2.7G)**

- 百度网盘地址: https://pan.baidu.com/s/1yENT4t7E5K1OrbOFS7WEvA?pwd=1234
- huggingface.co:  https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.03-0626.7z?download=true


:::

----

## V4.19 更新日志

- 默认启用硬件加速，会按"NVIDIA显卡（CUDA）→ AMD/Intel显卡（Vulkan）→ CPU兜底"的顺序自动挑最合适的方案。
- whisper.cpp 渠道在 Windows 上如果 Vulkan 可用，就能用 AMD/Intel 显卡加速语音识别。
- 用 audio.cpp 渠道做语音识别、文字配音时，会自动在后台起一个本地服务来复用模型，速度更快、资源占用更少，不再反复启动程序。 降噪、人声/背景声分离仍走原来的方式，不受影响。
- 合并了第三方 AI 聚合平台提供的多个翻译渠道。
- **配音**：修复了切换模型/风格/版本后仍误用旧缓存配音的问题；修复 ChatterBox 配音在全部命中缓存时失败的问题。
- **数字与金额朗读**：英文文本中序数词、小数、$1.5、£金额、€金额、百分号等现在能正确读出来；中文量词前的数字只转换匹配部分。
- **字幕处理**：批量格式转换支持原样复制已是目标格式的字幕、TXT 输出显示进度；.ass 转 SRT 时跳过绘图命令；修复带属性的开头标签残留。
- **语音识别**：Gemini 上传失败会重试并清理已上传音频；修复未降噪视频翻译标点丢失；MOSS 分块结果清理时间戳和说话人标签；支持在字幕命令行指定本地 Qwen3-ASR 模型。
- **其他**：修复 TTS 自定义音色列表报错、退出时 Windows 进程清理、代理 URL 大小写保持、临时目录清理保留 .pid 状态文件、翻译/配音延迟小数被取整等问题。
- **Index-TTS 增强**：支持 IndexTTS2 情感向量控制，并可按角色单独设置情感。

----

**解压注意事项：**

- 解压7z压缩包，解压后，找到 `sp.exe` 文件，双击即可启动软件,不可在压缩包内双击运行。
- 不要将软件解压到桌面或 C 盘的 `Program Files` 等需要管理员权限的文件夹下。
- 避免路径错误： 解压路径中不要包含中文、空格或特殊符号。
- 如果使用7zip软件解压提示错误，请尝试使用 [Bandizip](https://bandisoft.com/bandizip/) 或 [360压缩软件](https://yasuo.360.cn) 进行解压





----

::: danger 防骗声明

- 本软件是一款基于 [GPL-V3 协议](https://www.gnu.org/licenses/gpl-3.0.html) 发布的开源免费软件。您可以从 [官方GitHub仓库](https://github.com/jianchang512/pyvideotrans) 或 [文档站](/downpackage) 下载和使用源代码或Windows预打包版。

- 【未授权商业销售行为】
本开发者未授权任何实体或个人销售本软件(例如淘宝、闲鱼、拼多多等)。
任何通过付费渠道获取本软件的行为均与开发者无关，开发者未授权也未从中受益，对此不承担任何责任，如果你是花钱购买并且想退款，请自行找卖家退钱或平台投诉，勿找开发者。

- 【无需登录或认证】下载预打包版或部署源码后就直接可用，无需登录或卡密验证，凡是需要此类操作才可使用的，都不是官方原版，请知悉。

- 【关于第三方API】
第三方 API 需您自行提供账户和密钥（仅本地存储），相关费用你需自行在第三方平台充值或购买，与开发者无关，开发者仅在软件中提供API对接的技术规范。

[查看软件使用和许可协议了解更多...](/law)

:::


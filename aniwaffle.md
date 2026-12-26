---
title: Aniwaffle 语音合成
date: 2026-12-25 14:33:00
description: Aniwaffle 提供动漫风格的角色音色，用于英语和日语配音，支持情绪和声音标签以及原生立体声
---

## Aniwaffle 配音渠道

**这是什么？**

Aniwaffle 是一个在线语音合成服务，提供动漫风格的角色音色，支持英语和日语。同一个音色可以说这两种语言。

**特点：**
- 动漫风格的角色音色，支持英语和日语
- 可用标签控制情绪、耳语，以及笑声等声音
- 原生立体声，可让声音贴近左耳或右耳，适合 ASMR 和耳机收听
- 可使用自己 Aniwaffle 工作区里的音色

**前提条件：**
- pyVideoTrans 4.21 之后的版本
- 需要 Aniwaffle 账号和 API Key

## 获取 API Key

1. 登录 Aniwaffle，打开 https://aniwaffle.com/app/keys
2. 点击 **Create API key**，填写名称并创建
3. **立即复制并保存**，完整的 Key 只显示一次

## 在翻译软件中使用

### 第一步：填写 API Key

1. 打开视频翻译软件
2. 进入 **菜单 → TTS设置 → Aniwaffle TTS**
3. 将 API Key 填入 **密钥SK**
4. 选择 **模型**：

| 模型 | 适合 |
|------|------|
| `waffle:0.1-flash-preview` | 日常对白，默认 |
| `waffle:0.1-preview` | 表现力更强的角色演绎 |
| `waffle:0.1-stereo-preview` | 立体声，声音可放在左边或右边 |

5. 点击 **测试** 按钮
6. 如果提示 `Test Ok`，点击 **保存修改**

### 第二步：选择配音角色

1. 回到软件主界面
2. 在 **配音渠道** 中选择 `Aniwaffle`
3. 在 **目标语言** 中选择英语或日语
4. 在 **配音角色** 中选择想使用的角色，例如 `Kohana`

> **注意**：在命令行中可填写角色名称或 ID，例如 `--tts_type 42 --voice_role Kohana` 或 `--voice_role builtin_voice_068`。

### 更新角色列表

内置角色已经在列表中。如需添加自己工作区里的音色：

1. 打开 **菜单 → TTS设置 → Aniwaffle TTS**
2. 点击 **更新[我的声音]**，等待完成
3. 回到主界面重新选择配音角色，因为更新后会变回 `No`

## 情绪、声音和位置标签

标签可以控制一句话怎么说。完整列表见 [情绪和声音标签](https://aniwaffle.com/docs/emotion-tags) 和 [位置标签](https://aniwaffle.com/docs/stereo)。

翻译单个视频时，可在配音开始前添加标签：

1. 在 **修改待配音的字幕并指定发音角色** 窗口中，先停止倒计时
2. 双击字幕文字，加入标签
3. 点击 **保存修改并继续下一步**

声音标签写在方括号里。其他标签请用 `&lt;` 和 `&gt;` 代替 `<` 和 `>`，因为读取字幕时会去掉普通的尖括号标签。

**示例1：开心地说一句，然后笑**

```
&lt;happy&gt;The cat ate the first slice!&lt;/happy&gt; [laughing]
```

**示例2：在左耳边耳语**

位置标签需要选择模型 `waffle:0.1-stereo-preview`。

```
&lt;left:near&gt;&lt;whispering&gt;Can you hear the rain?&lt;/whispering&gt;&lt;/left:near&gt;
```

> **注意**：用 `&lt;` 和 `&gt;` 写的标签不会出现在硬字幕里，方括号里的声音标签会显示。

## 注意事项

1. **商用**：内置音色中只有 Kohana、Miharu、Shiho 可商用，并且账号需要 [具备商用条件](https://aniwaffle.com/docs/api-reference#billing)
2. **配音语速**：手动设置的配音语速对该渠道无效，自动加速对齐字幕正常可用
3. **同时配音数量**：超过账号允许的数量时，多出的字幕会排队等待
4. **重新配音**：再次执行任务时，不在缓存中的字幕可能会再次计费

## 常见错误

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| `HTTP 401 unauthorized` | API Key 无效 | 检查 Key，或创建新的 Key |
| `HTTP 402 insufficient_credit` | 该行字幕超过账号允许的长度，或余额不足 | 缩短该行字幕，或检查账号 |
| 使用立体声模型时出现 `HTTP 403 capability_disabled` | Free 或 Starter 账号的 [立体声试用次数](https://aniwaffle.com/docs/api-reference#billing) 已用完，每行字幕用掉一次 | 换用其他模型，或检查账号 |
| 更新角色后没有配音 | 配音角色变回了 `No` | 重新选择配音角色 |

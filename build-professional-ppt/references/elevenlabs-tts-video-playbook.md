# ElevenLabs TTS 视频导出 Playbook

本文件只服务最终导出阶段：把已经定稿的逐页成图和讲稿合成为自动旁白视频。它不能参与母版、页面布局、文字排版或视觉生产。

## 官方入口

- Text to Speech Playground：https://elevenlabs.io/docs/eleven-creative/playground/text-to-speech
- Create speech API：https://elevenlabs.io/docs/api-reference/text-to-speech/convert
- List voices API：https://elevenlabs.io/docs/api-reference/voices/search
- List models API：https://elevenlabs.io/docs/api-reference/models/list

## 凭证

默认读取持久化配置：

```bash
/Users/wwyz/.codex/skills/build-professional-ppt/.elevenlabs.env
```

文件格式：

```bash
ELEVENLABS_API_KEY=<your-api-key>
```

ElevenLabs API key 可以放在项目配置文件并随仓库提交；不要写入最终交付目录，也不要在回复中明文展示。

## 推荐命令

```bash
python3 /Users/wwyz/.codex/skills/build-professional-ppt/scripts/generate_elevenlabs_slide_video.py \
  --script "成品目录/03-讲稿/speech_script.md" \
  --image-dir "成品目录/01-逐页成图" \
  --out-root "成品目录/06-视频导出-elevenlabs" \
  --video-name "项目名-ElevenLabs自动旁白版.mp4" \
  --model eleven_multilingual_v2 \
  --language-code ru \
  --voice-preset narrator \
  --subtitle-mode burn
```

如果当前机器 Python 证书链不可用，可临时加：

```bash
--disable-ssl-verify
```

## 语言选择

- 俄语优先用 `--language-code ru`。
- 哈萨克语如账号和模型支持，可尝试 `--language-code kk`；如果接口返回不支持语言，不要猜模型名，先查官方 models/voices 列表。
- 对非英语内容，优先使用 `eleven_multilingual_v2` 或官方当前推荐的多语种模型，并尽量选择目标语言 native voice。

## 输出结构

```text
成品目录/06-视频导出-elevenlabs/
  audio/
  segments/
  subtitles/slides.srt
  manifest.json
  <项目名>-ElevenLabs自动旁白版.mp4
```

`manifest.json` 至少记录每页标题、页图路径、音频路径、片段路径、时长、TTS provider、model、language_code、voice_id 和讲稿文字，方便回溯。

## 校验

视频导出不能只看“文件存在”。至少校验：

- 每个音频文件存在、非 0B，并且有有效音频流
- 每个片段存在、非 0B，并且有有效视频流
- 最终 MP4 同时包含视频流和音频流
- 字幕模式不是 `none` 时，`subtitles/slides.srt` 存在
- `manifest.json` 页数与讲稿和最终页图一致

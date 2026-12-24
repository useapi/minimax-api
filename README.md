# Hailuo API and MiniMax API examples: Hailuo 3.0 video, Speech 2.8 and Music 3.0 (useapi.net)

Node.js examples for the [MiniMax Hailuo API](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api). They make Hailuo videos and MiniMax speech on your own subscriptions, and the same API makes images and songs. You need no key for MiniMax's developer platform and no prepaid balance. useapi.net is a third-party service, not affiliated with MiniMax.

Hailuo AI and MiniMax Audio are two separate subscriptions, and their credits are separate too. Take the one for what you make, or both:

| You make | Subscription | What it costs a month (as of December 2026) |
|---|---|---|
| Videos and images | [Hailuo AI](https://hailuoai.video/subscribe) | Free, Standard $10.50, Pro $38, Master $89 or Max $216 |
| Songs and speech | [MiniMax Audio](https://www.minimax.io/audio/subscribe) | Free, Starter $5, Creator $15, Standard $30 or Pro $99 |

[![A red wooden boat on a pond at sunset, a frame of a Hailuo 3.0 Max video made with the MiniMax Hailuo API from a first and a last image](https://media.useapi.net/minimax/2026-12-22-video-tutorial/hailuo-3.0-max-first-last-frame-boat-turns-red-480p-poster.jpg)](https://useapi.net/docs/articles/minimax-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)

*Hailuo 3.0 Max, made from a first and a last image through this API. [See the video and its request in the tutorial](https://useapi.net/docs/articles/minimax-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api).*

## New in December 2026

- **December 23:** [Hailuo 3.0 Max](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) makes videos of 5 to 15 seconds with sound, from text, a first image, or a first and last image.
- **December 23:** [GPT Image 2.5 Sunburst and Flare](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models), in up to 4K with up to 16 reference images.
- **December 23:** accounts show their plan, and [GET /features](https://useapi.net/docs/api-minimax-v1/get-minimax-features?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) reads it at once.
- **December 22:** [video templates](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-agent-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) that come with a list of suggested texts work again.

## Models and features

[Prices](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#services=minimax) shows what each model costs on every plan. The [MiniMax API page](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) has all sizes, lengths and limits.

### Video, on your Hailuo AI subscription

All models run on one call, [POST /videos/create](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api). The Hailuo models work on a free account too, with the trial credits it gets once. Veo and Seedance need Hailuo AI Standard or higher.

| Model | What it does |
|---|---|
| [Hailuo 3.0 Max (MiniMax H3 Max)](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#the-newest-models) `Hailuo-3.0-Max` | 5 to 15 seconds in 480p or 768p with sound, from text, a first image, or a first and last image |
| [Hailuo 3.0 (MiniMax H3)](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#the-newest-models) `Hailuo-3.0` | 4 to 15 seconds in 768p or 2K with sound. Takes up to 9 [reference images, 3 videos and 3 sound clips](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#reference-files) |
| [Seedance 2.0, 2.0 Fast and 2.0 Mini](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#the-newest-models) `Seedance-2.0`, `Seedance-2.0-Fast`, `Seedance-2.0-Mini` | 4 to 15 seconds, in up to 4K on Seedance 2.0 and 720p on the other two, with the same kinds of references |
| [Veo 3.1 and Veo 3.1 Fast](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models-with-options) `Veo-3.1`, `Veo-3.1-Fast` | 8 seconds with sound, in up to 4K on Veo 3.1 and 1080p on Fast |
| [Veo 3.1 Subject Reference and Veo 3.1 Fast Subject Reference](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models-with-options) `Veo-3.1-S2V`, `Veo-3.1-S2V-Fast` | Keeps the people or things from up to 14 images in the video |
| [Hailuo 2.3 and 2.3 Fast](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models-with-options) `T2V-2.3`, `I2V-2.3`, `I2V-2.3-Fast` | 6 or 10 seconds in 768p, or 6 seconds in 1080p |
| [Hailuo 02](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models-with-options) `02` | 512p to 1080p, with an end image if you like |
| [Hailuo 01](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#the-older-models) family | Director for camera moves, Live for a photo that moves, Subject Reference for the same person in every video |
| [Video templates](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-agent-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) | Turns your text or photo into a finished video |
| [MiniMax Agent](https://useapi.net/docs/api-minimax-v1/post-minimax-agent?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) | Makes videos, images, speech and music in one job from one prompt |

### Images, on your Hailuo AI subscription

All models run on [POST /images/create](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) and need Hailuo AI Standard or higher.

| Model | What it does |
|---|---|
| [GPT Image 2.5 Sunburst and GPT Image 2.5 Flare](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `gpt-image-2.5-sunburst`, `gpt-image-2.5-flare` | 1K to 4K, up to 16 reference images |
| [MiniMax H3 Image and MiniMax H3 Image Highspeed](https://useapi.net/docs/articles/minimax-h3-image-api?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) `h3-image`, `h3-image-highspeed` | MiniMax's own image model, 1K to 4K, up to 16 reference images |
| [Midjourney V7 and Niji 7](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `midjourney-v7`, `midjourney-niji7` | 4 images per request, up to 14 reference images |
| [Nano Banana Pro and Nano Banana 2](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `nano-banana-pro`, `nano-banana-2` | Up to 4K, up to 14 reference images |
| [GPT Image 2 and GPT Image 1.5](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `gpt-image-2`, `gpt-image-1.5` | GPT Image 2 in up to 4K with up to 16 reference images |
| [Seedream 5.0 and Seedream 4.5](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `seedream-5.0`, `seedream-4.5` | Up to 3K on 5.0 and 4K on 4.5, up to 14 reference images |
| [image-01](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `image-01` | The cheapest one, with one character as a reference |

### Speech and songs, on your MiniMax Audio subscription

These run on every MiniMax Audio plan, the free one too.

| Model or feature | What it does |
|---|---|
| [MiniMax Speech 2.8 HD and MiniMax Speech 2.8 Turbo](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) `speech-2.8-hd`, `speech-2.8-turbo` | Text to speech in more than 600 voices, with [emotions, sounds and pauses](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#emotions-sounds-and-pauses) and [word timings](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#word-timings). HD takes up to 5,000 characters, Turbo 10,000 |
| [Older speech models](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#models) | MiniMax Speech 2.6 HD, MiniMax Speech 2.6 Turbo, MiniMax Speech 2.5 HD Preview, MiniMax Speech 2.5 Turbo Preview, and the 02 and 01 models |
| [Voice cloning](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-clone-voice?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) | Makes a voice from your recording, without credits |
| [Speech in one call](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-create-mp3?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) and [streaming](https://useapi.net/docs/api-minimax-v1/streaming-guide?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) | Gives you the MP3 right away, or the sound while it is made |
| [MiniMax Music 3.0 and Music 2.6](https://useapi.net/docs/api-minimax-v1/post-minimax-music-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) `music-3.0`, `music-2.6` | Makes full songs with vocals |
| [Covers](https://useapi.net/docs/api-minimax-v1/post-minimax-music-reference?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) | Sings a track you upload in a new style |

## Examples

Each example reads its prompts from a JSON file, sends them, waits for each result and downloads it.

| Example | What it does | Tutorial |
|---|---|---|
| [`video/`](./video) | Makes a batch of videos from text or images with Hailuo 3.0, 2.3 or 02, Seedance 2.0 or Veo 3.1. You name the model for each prompt, and the batch runs on all your connected accounts | [How to Generate Hailuo 02 and 2.3 Video with curl: MiniMax Tutorial](https://useapi.net/docs/articles/minimax-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) |
| [`speech/`](./speech) | Makes a batch of narration MP3s with Speech 2.8, in one of the voices or your cloned one | [How to Generate Text-to-Speech (TTS) Audio with the MiniMax (Hailuo) API](https://useapi.net/docs/articles/minimax-speech-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) |

Music has no example here yet. The [ai-music-comparison](https://github.com/useapi/ai-music-comparison) repo makes songs with MiniMax Music 3.0 next to other services.

## Quick start

You need three things:

- [Node.js](https://nodejs.org) v21 or newer. There is nothing else to install.
- A useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api). One [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) covers every useapi.net API and 3 MiniMax accounts. Each extra $10 a month adds 3 more.
- A connected [MiniMax account](https://useapi.net/docs/start-here/setup-minimax?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api).

```bash
git clone https://github.com/useapi/minimax-api.git
cd minimax-api/video
node ./videos.mjs <API_TOKEN>
```

`API_TOKEN` is your useapi.net token. The script finds your connected accounts and shares the batch between them. Put your own prompts in `videos.json`. [POST /videos/create](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) explains every parameter.

For speech instead of video:

```bash
cd minimax-api/speech
node ./speech.mjs <API_TOKEN> --voices british   # find a voice_id
node ./speech.mjs <API_TOKEN>                    # generate lines.json
```

## MCP server

[![MiniMax MCP connector](https://glama.ai/mcp/connectors/net.useapi/minimax/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/minimax)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for MiniMax, so an AI assistant such as the Claude app, ChatGPT, Claude Code, Cursor or VS Code Copilot can use it on your MiniMax accounts. It has 38 tools: video from text, images or references with Hailuo 3.0, 3.0 Max, 2.3 and 02, Veo 3.1 and Seedance 2.0, video templates and the MiniMax agent; images; songs with MiniMax Music; text-to-speech, voice cloning and the voice list; uploads, your history and running jobs. Nothing to install or run locally.

- Endpoint: `https://api.useapi.net/v1/minimax/mcp`
- Transport: Streamable HTTP
- Authorization: your useapi.net API token in the `Authorization: Bearer …` header, and an account connected with the [MiniMax setup](https://useapi.net/docs/start-here/setup-minimax?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api). The Claude app and ChatGPT sign in with OAuth instead.
- Listed in the official MCP Registry as `net.useapi/minimax`

Claude Code:

```bash
claude mcp add --transport http useapi-minimax https://api.useapi.net/v1/minimax/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
```

Cursor, VS Code, Windsurf, the Claude app, ChatGPT and the full tool list: [MiniMax MCP server docs](https://useapi.net/docs/api-minimax-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api). useapi.net is a third-party API, not affiliated with MiniMax.

## Use with Claude Code

This repo is also a Claude Code plugin marketplace. The plugin adds the hosted MiniMax MCP server, and reads your token from the `USEAPI_TOKEN` environment variable, so set it before you start Claude Code:

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token
```

Then, inside Claude Code:

```
/plugin marketplace add useapi/minimax-api
/plugin install minimax@useapi-minimax
```

On Claude Code 2.1.275 or later, `/plugin install minimax --marketplace useapi/minimax-api` does both in one step. Run `/mcp` to check that `useapi-minimax` is connected.

## Use with Gemini CLI

This repo is also a Gemini CLI extension with the same MCP server:

```bash
gemini extensions install https://github.com/useapi/minimax-api
```

The install asks for your useapi.net API token and keeps it in the system keychain. Change it later with `gemini extensions config useapi-minimax`, and check the connection with `gemini mcp list`.

## Common questions

<!-- Follows useapi.net/docs/api-minimax-v1 and /mcp (_includes/minimax/mcp-vs-official.md in the docs repo), read 2026-12-23. Official prices, as on the overview: https://platform.minimax.io/docs/pricing/overview (MiniMax H3 $0.08 a second at 768p and $0.13 at 2K, Speech 2.8 HD $0.10 for 1,000 characters, music $0.15 a song and closed to new users since 2026-08-20). The useapi.net subscription is never added into a comparison. -->

### Is there a Hailuo API?

Yes, through useapi.net it runs on the Hailuo AI subscription you already have. A second of Hailuo 3.0 (MiniMax H3) video at 768p costs $0.056 on Hailuo AI Max, and $0.08 on MiniMax's own [developer platform](https://platform.minimax.io/docs/pricing/overview) (as of December 2026). The same plan also makes Veo and Seedance videos and Midjourney, Nano Banana and GPT Image images, which that platform doesn't sell.

### How much does the MiniMax API cost?

Through useapi.net, a second of Hailuo 3.0 at 2K costs $0.082 on Hailuo AI Max paid for a year. MiniMax's own platform charges $0.13 (as of December 2026). Each video uses the credits of your plan. The useapi.net [subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) is $15 a month on top. [Prices](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#services=minimax) has every model on every plan. The [price calculator](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#calculator) works out the cost of your own request.

### Is there a MiniMax text-to-speech (TTS) API?

Yes, and through useapi.net 1,000 characters with Speech 2.8 HD cost $0.033 on a MiniMax Audio Pro plan ($99 a month). MiniMax's own platform charges $0.10 (as of December 2026). You choose from more than 600 voices, and [cloning your own](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-clone-voice?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) costs no credits. The [`speech/`](./speech) example makes a batch of recordings.

### Is there a MiniMax music API?

Yes, through useapi.net it is open to everyone. MiniMax's own music API has been closed to new users since August 20, 2026. [POST /music/create](https://useapi.net/docs/api-minimax-v1/post-minimax-music-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) makes a full song with Music 3.0 for $0.010 on MiniMax Audio Pro. MiniMax charges the customers it still has $0.15 a song (as of December 2026).

### Do I need a MiniMax API key?

Through useapi.net, no. You use a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) and connect your Hailuo AI account with [Setup MiniMax](https://useapi.net/docs/start-here/setup-minimax?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api). That works in your browser, with nothing to install and no balance to pay in first.

### Is there a MiniMax MCP server?

Yes, through useapi.net: a hosted [MiniMax MCP server](https://useapi.net/docs/api-minimax-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) with 38 tools for your Hailuo AI and MiniMax Audio plans, with nothing to install. MiniMax's own [MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) needs a developer API key and you run it yourself. It has no songs, covers, Veo 3.1 or Seedance 2.0 videos, templates or agent ([comparison](https://useapi.net/docs/api-minimax-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#useapinet-vs-minimaxs-own-mcp-server)).

More answers: [MiniMax API questions](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#questions) and the [questions of the video tutorial](https://useapi.net/docs/articles/minimax-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api#frequently-asked-questions).

## Tutorials and videos

- [How to Generate Images with the MiniMax H3 Image API](https://useapi.net/docs/articles/minimax-h3-image-api?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)
- [How to Generate Hailuo 02 and 2.3 Video with curl: MiniMax Tutorial](https://useapi.net/docs/articles/minimax-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api): also has Hailuo 3.0 Max, Veo 3.1 and a complete Node.js example
- [How to Generate Text-to-Speech (TTS) Audio with the MiniMax (Hailuo) API](https://useapi.net/docs/articles/minimax-speech-bash?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api): voices, emotions, word timings, voice cloning and streaming
- [Sora 2 API Alternatives Compared, With Code: Seedance 2.5, Omni Flash, MiniMax H3, Kling v3](https://useapi.net/docs/articles/sora-2-api-alternatives?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)
- [Seedance 2.0 and 2.5 API Pricing: Every Route, Compared](https://useapi.net/docs/articles/seedance-2-api-pricing?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)
- [Suno API Alternative: ACE Music, Mureka, Lyria 3.5, TemPolor and MiniMax](https://useapi.net/docs/articles/suno-api-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)
- [Five AI Music APIs on the Same Six Briefs: ACE Music v1, TemPolor v4.8, MiniMax Music-3.0, Lyria 3.5 and Mureka V9.5](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)
- [AI Music APIs Compared: Mureka vs MiniMax vs ElevenLabs vs Lyria 3 Pro](https://useapi.net/docs/articles/ai-music-api-comparison?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)
- YouTube: [The Lady, MiniMax I2V 2.3](https://youtube.com/shorts/pc9WNBGRBg8) and [Cupcake is no good, Hailuo 02](https://youtube.com/shorts/38I2M0EbqSg)

More example repos: [seedance-2-api](https://github.com/useapi/seedance-2-api), [sora-2-alternatives](https://github.com/useapi/sora-2-alternatives) and [runway-api](https://github.com/useapi/runway-api).

## 中文说明

这是 [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) 的海螺 API（MiniMax Hailuo API）示例代码（Node.js）。示例代码用你自己的订阅生成海螺视频和 MiniMax 语音，同一个 API 还能生成图片和歌曲。无需 MiniMax 开发者平台的 API Key，也无需预存余额。useapi.net 是第三方服务，与 MiniMax 及海螺 AI 无关联。

海螺 AI 和 MiniMax Audio 是两个独立的订阅，积分也不通用（价格截至 2026 年 12 月）：

| 生成内容 | 订阅 | 每月价格 |
|---|---|---|
| 视频和图片 | [Hailuo AI](https://hailuoai.video/subscribe) | 免费，Standard 10.50 美元，Pro 38 美元，Master 89 美元，Max 216 美元 |
| 歌曲和语音 | [MiniMax Audio](https://www.minimax.io/audio/subscribe) | 免费，Starter 5 美元，Creator 15 美元，Standard 30 美元，Pro 99 美元 |

- **视频：** 海螺 3.0 Max（MiniMax H3 Max，5 到 15 秒，带声音）、海螺 3.0（MiniMax H3，最高 2K）、海螺 2.3 / 02 / 01，以及 Seedance 2.0 和 Veo 3.1。见 [POST /videos/create](https://useapi.net/docs/api-minimax-v1/post-minimax-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)。
- **图片：** GPT Image 2.5 Sunburst 和 Flare、MiniMax H3 Image、Midjourney V7、Nano Banana Pro、Seedream 5.0 等。见 [POST /images/create](https://useapi.net/docs/api-minimax-v1/post-minimax-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)。
- **语音：** Speech 2.8，超过 600 种音色，[克隆声音](https://useapi.net/docs/api-minimax-v1/post-minimax-speech-clone-voice?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)不消耗积分。
- **歌曲：** Music 3.0 和 2.6。MiniMax 官方音乐 API 自 2026 年 8 月 20 日起不再向新用户开放，通过 useapi.net 仍可使用。
- **价格对比（截至 2026 年 12 月）：** 海螺 3.0 768p 在 Hailuo AI Max 套餐上每秒 0.056 美元，MiniMax 官方[开发者平台](https://platform.minimax.io/docs/pricing/overview)为 0.08 美元。2K 在按年付费的 Max 套餐上每秒 0.082 美元，官方为 0.13 美元。Speech 2.8 HD 每 1,000 个字符在 MiniMax Audio Pro 套餐上为 0.033 美元，官方为 0.10 美元。useapi.net 订阅另收每月 15 美元。

示例：[`video/`](./video)（批量生成视频，每条提示词可选模型，并分配到所有已绑定的账号）和 [`speech/`](./speech)（批量生成语音旁白）。运行命令见上方 [Quick start](#quick-start)。完整文档：[MiniMax API](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)。账号绑定：[Setup MiniMax](https://useapi.net/docs/start-here/setup-minimax?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)。

海螺现在能用吗？查看[状态页面](https://useapi.net/status?api=minimax&utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api)。

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) is a third-party REST API for AI services. The MiniMax API works with your own [Hailuo AI](https://hailuoai.video/subscribe) and [MiniMax Audio](https://www.minimax.io/audio/subscribe) subscriptions. The [MiniMax API page](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api) has all calls, models and links.

Is MiniMax working right now? See the [status page](https://useapi.net/status?api=minimax&utm_source=github.com&utm_medium=referral&utm_campaign=minimax-api).

Ask questions on our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api). Guides and tutorials are on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.

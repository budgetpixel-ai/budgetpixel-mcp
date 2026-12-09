# BudgetPixel MCP Server

Generate AI images, video, music, and sound effects — and upscale them — from any
MCP-compatible client.

BudgetPixel is a remote MCP server. There is nothing to install and no API keys to manage:
connect once, sign in with Google, and your BudgetPixel plan credits and discounts apply
automatically.

**Endpoint:** `https://mcp.budgetpixel.com/mcp` (Streamable HTTP, OAuth)

## Setup

**Claude Code**

```bash
claude mcp add budgetpixel --transport http https://mcp.budgetpixel.com/mcp
```

**Cursor, Windsurf, and other config-file clients**

```json
{
  "mcpServers": {
    "budgetpixel": {
      "type": "http",
      "url": "https://mcp.budgetpixel.com/mcp"
    }
  }
}
```

**Claude, ChatGPT, and other connector UIs** — add a custom connector pointing at
`https://mcp.budgetpixel.com/mcp`.

Step-by-step guides for each client: [budgetpixel.com/mcp](https://budgetpixel.com/mcp)

## Tools

34 tools on one OAuth connection, at the same prices as budgetpixel.com. Failed jobs are never charged.

### Create

| Tool | What it does |
|---|---|
| `generate_image` | Text-to-image, editing, image-to-image and multi-reference generation |
| `generate_video` | Text-to-video, image-to-video (start plus optional end frame), reference-to-video and video-to-video editing |
| `finalize_video_draft` | Render a Seedance 2.5 480p draft you like at 1080p, with the same motion, framing and sound |
| `generate_music` | Full songs from a prompt and/or your own lyrics, instrumentals, or a soundtrack for a video |
| `generate_sound_effect` | Foley, ambience, UI sounds, impacts and transitions, optionally synced to a video's events |
| `generate_speech` | Text to speech in about 1,800 voices, each able to read 120 languages |
| `search_voices` | Find a voice for `generate_speech` by language, gender, age, use or description |
| `generate_lip_sync` | Make a photo talk or sing: one face image and one audio clip become a talking video |
| `generate_3d_model` | Turn one picture into a textured 3D model (GLB, plus FBX, USDZ and STL on some models) |
| `generate_depth_map` | Turn a video into a flicker-free depth map video to use as a control or reference |

### Improve

| Tool | What it does |
|---|---|
| `upscale_image` | Higher resolution in seconds, or creative detail enhancement steered by a prompt |
| `upscale_video` | Topaz Labs to 1080p or 4K, or FLUX 3 Video Upscale at 1.5x to 3x, inputs up to 20 seconds |

### Characters, wardrobe and poses

| Tool | What it does |
|---|---|
| `list_characters` | The characters you can cast with an `@handle` in any image or video prompt: the free BudgetPixel AI influencers plus your own and collected characters |
| `get_character` | One character in full: look, personality, directing notes and every picture |
| `recommend_influencers` | The AI influencers who fit a brief, each with why, an idea and a ready-to-use prompt |
| `search_wardrobe` | Clothes to put on a character: your own items, the ones you saved and the free library |
| `get_wardrobe_item` | One wardrobe item in full, with its picture and how to use its `@handle` |
| `add_wardrobe_item` | Add clothes to your wardrobe from a picture or a shop link so a character can wear them |
| `search_poses` | A body pose from the pose library to put a character in |
| `get_pose` | One pose in full: description, difficulty, props and every mannequin picture |
| `design_pose` | Design a pose the library doesn't have |
| `check_pose_design` | Follow a `design_pose` job until it is done |
| `make_pose_view` | Add a camera angle a pose doesn't have yet |
| `check_pose_view` | Follow a `make_pose_view` job until it is done |

### Libraries

| Tool | What it does |
|---|---|
| `search_stock_images` | Search BudgetPixel's free stock image library, with each image's CC BY credit line (10 credits per search, any plan) |
| `search_stock_audio` | Search BudgetPixel's free sound effect and background music libraries, with each item's CC BY credit line (10 credits per search, any plan) |

### Jobs, files and account

| Tool | What it does |
|---|---|
| `check_generation_status` | Poll a running job and collect the finished media |
| `get_generation_history` | Your recent generations, reusable as inputs |
| `save_to_assets` | Keep a generation in your BudgetPixel library (connector results expire after about a day) |
| `upload_media` | Upload a local file and get a URL to use as a generation input |
| `list_models` | The live model catalog with prices, role hints and per-model input limits |
| `get_credit_balance` | Remaining credits, plan and usage |

### Community

| Tool | What it does |
|---|---|
| `create_social_post` | Publish a finished generation to the public BudgetPixel community feed, optionally into one of your clan themes |
| `list_my_themes` | The live clan themes you can post to, from the clans you own or have joined |

## How jobs work

Generation tools return a job id rather than the finished media.

| Tool | Poll with | Typical wait |
|---|---|---|
| `generate_image` | `check_generation_status` | seconds |
| `generate_video`, `finalize_video_draft` | `check_generation_status` | minutes |
| `generate_music` | `check_generation_status` with `type: "music"` | a few minutes |
| `generate_sound_effect` | `check_generation_status` with `type: "sound_effect"` | ~15s text, minutes for video |
| `generate_speech` | `check_generation_status` with `type: "speech"` | seconds |
| `generate_lip_sync` | `check_generation_status` with `type: "lip_sync"` | minutes |
| `generate_3d_model` | `check_generation_status` with `type: "3d"` | 2 to 5 minutes |
| `generate_depth_map` | `check_generation_status` with `type: "depth"` | 1 to 2 minutes |
| `design_pose` | `check_pose_design` | 3 to 6 minutes |
| `make_pose_view` | `check_pose_view` | 30 to 90 seconds |
| `upscale_image` | returns the result directly | seconds |
| `upscale_video` | call `upscale_video` again with just `job_id` | minutes |

Music, sound effect, speech, lip-sync, 3D and depth ids need the matching `type` argument;
without it the id is read as an image job.

Local files must go through `upload_media` first: video and audio inputs on `generate_video`
accept URLs only.

## Requirements

A BudgetPixel account. Browsing the model catalog is free, and any plan can search the free
stock image, sound effect and background music libraries (10 credits per search). Generation,
upscaling, uploads and publishing need a paid plan: Basic, Premium, Pro or Ultra, from $10 a
month. See [budgetpixel.com/pricing](https://budgetpixel.com/pricing).

## Call the same models from code

Every model the connector reaches is also on the [BudgetPixel API](https://budgetpixel.com/api),
one key for all of them ([docs](https://docs.budgetpixel.com/introduction)). Copy-paste cURL,
Python and Node.js examples per model:

- [Seedance 2.5 API](https://github.com/budgetpixel-ai/Seedance-2.5-API)
- [Wan 3.0 API](https://github.com/budgetpixel-ai/Wan-3.0-API)
- [Kling 4.0 API](https://github.com/budgetpixel-ai/Kling-4.0-API)
- [Seedream 5.5 API](https://github.com/budgetpixel-ai/Seedream-5.5-API)
- [Seedream 5.0 Pro API](https://github.com/budgetpixel-ai/Seedream-5.0-Pro-API)
- [Nano Banana Pro API](https://github.com/budgetpixel-ai/Nano-Banana-Pro-API)

## Links

- [budgetpixel.com/mcp](https://budgetpixel.com/mcp) — setup guides
- [budgetpixel.com](https://budgetpixel.com) — the platform
- [Cursor plugin](https://github.com/budgetpixel-ai/cursor-plugin)

## Support

[support@budgetpixel.com](mailto:support@budgetpixel.com)

## More from BudgetPixel

The same BudgetPixel account also runs these studios in the browser:

- [Director](https://budgetpixel.com/director): an AI movie maker that turns an idea into a short film, step by step.
- [Music Video Studio](https://budgetpixel.com/music-video): an AI music video maker. Bring your song; the singers lip-sync to it.
- [Recast](https://budgetpixel.com/recast): recast a short video with a new cast, keeping the moves, timing and sound.
- [Clip Studio](https://studio.budgetpixel.com): an [AI shorts generator](https://studio.budgetpixel.com/shorts-studio), an [AI B-roll generator](https://studio.budgetpixel.com/broll-studio) and a [faceless video generator](https://studio.budgetpixel.com/explainer-studio) for your own footage.
- [Design Studio](https://budgetpixel.com/design): an AI designer with free, editable templates.

## License

MIT — see [LICENSE](LICENSE).

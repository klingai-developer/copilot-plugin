# Kling AI Model & Tool Routing Notes (China Mainland / klingai.com)

All capabilities are governed at runtime by `who_am_i.availableModels` and the tool schemas returned by `https://klingai.com/mcp/plugin`.

## Video Models & Upgrade Flow

- **Kling 4.5 Preview (`kling-video-v4_5_preview`)**: When present in live `who_am_i`, supports 3-45s duration (1s steps), up to 16,000 prompt tokens, `480p` draft and `1080p` final (`first_image` required on `image_to_video`; optional `tail_image`). Account defaults depend on tier (members default `1080p` / `30s`; non-members default `480p` / `10s`). Do not override server caps or silently downgrade on `AUTH.MembershipNeed`.
- **Draft-to-final (`draft_to_final_video`)**: Upgrades a completed, non-expired `480p` draft (`canUpscaleFinal=true`) to `1080p` via `model: "kling-video-v4_5_preview"` and `source_work` from the latest `workRef`.
- **Kling 4.0 (`kling-video-v4_0`)**: Supports 3-30s, `1080p`, keyframes (`keyframe_*`), optional HDR where declared, and multimodal references (`omni_ref_video` with images, videos, `URL`/`VOICE_ID` audio, and Elements). Video modification uses `omni_ref_video` (`1080p` <= 30s clips, short edge >= 700px).
- **Kling 4.0 Flash (`kling-video-v4_0_flash`)**: Fast 3-20s generation at `720p`.

## Image, Elements & Audio

- **Images**: `text_to_image` and `image_to_image` (Kling Image 4.0, optional `story_mode` + `imageCount` when declared in live `who_am_i`).
- **Elements & Motion**: Manage reusable subject assets with `element_create` / `element_list` / `element_get` / `element_update` / `element_delete` and browse motion presets with `motion_library_list` for `motion_control`.
- **Audio (`kling-audio-v1_0`, gradual rollout)**: Verify `text_to_audio`, `audio_edit`, and `voice_*` tools in live `tools/list` and `who_am_i` before calling or uploading audio samples. Supports `fast` mode (single mix) and `pro` mode (4-track stems downloadable as `MP3` or `WAV` via `query_tasks`). If unavailable for the current account, explain the rollout status and stop without retrying.

# Changelog

All notable changes to the MIPPIA API will be documented in this file.

---

## v1.1.6 (2026-12-21)

### Fixed (documentation)
- **`youtube-labeling` result**, checked against a real result: there is no `gen_level_en` field; `final_result.prov21` (the Pro-V2.1 verdict, with `lyrics_excerpt`) and `final_result.gen_windows` (per-window values) are documented; `model_results` holds one entry per model, ending with `youtube_label`, not per-window details.

---

## v1.1.5 (2026-12-21)

### Added
- **Upload Video API**: `POST /api/v1/video` takes a music video (mp4, mov, mkv, webm, avi; up to 2 GB), extracts its audio and returns a `musicId`, the same response as `POST /api/v1/music`. Use the `musicId` with any analysis. `youtube-labeling` also analyzes the video for the AI music-video sub-label (`sub_labels.ai_mv`). Requests stay `{"musicId": "..."}`.
- **List uploads**: `GET /api/v1/music` lists your uploads, newest first, with `page` and `limit`.

### Changed
- **Uploads check the API key first**: `POST /api/v1/music` and `POST /api/v1/video` reject a missing or wrong key (`401` / `404`) before the file is received.
- **Upload limits documented**: audio up to 2 GB in 12 formats; only the first 10 minutes are analyzed.
- **Pricing**: subscriptions are gone. The pricing page now lists Free (10 credits a month), Pay-as-you-go ($1 = 1 credit) and Enterprise.
- **Rate limit**: 1,000 requests per minute on every plan.

### Fixed (documentation)
- Webhooks are sent only when a task ends (`success` / `failure`), and the body is the analysis output, not the polling envelope. The "Processing" callback examples were removed.
- Lyric plagiarism results use `"status": "success"`, not `"completed"`.
- The authentication example used the old direct file upload; it now sends a `musicId`.

---

## v1.1.4 (2026-12-17)

### Added
- **AI Detection model `youtube-labeling`** (Enterprise): `POST /api/v1/ai-detection/youtube-labeling`, same request as the other models. Gives the YouTube 3-level AI label (`gen_level`: `FULL_GEN` / `PARTIAL_GEN` / `NO_GEN`) with its reason, and four sub-labels in `final_result.sub_labels`: AI accompaniment, AI vocals, AI lyrics (reference only, not used in the label) and AI music video (`영상 미입력` when the track has no video).

### Changed
- **AI Detection model `pro-v2`**: new detection head for Suno v6.1 and Lyria 4 (Lyria 4: 100%, previously about 74%; Suno v6.1: 20/20; no new false positives on human-made sets). Request and response format are unchanged.
- **AI Detection model `pro-v2.1`**: its final score includes the new `pro-v2` head; evaluated on Lyria 4 (99.5%) and Suno v6.1 (20/20) with no false positives on 502 human-made YouTube tracks. Request and response format are unchanged.

---

## v1.1.3 (2026-12-14)

### Added
- **AI Detection model `pro-v2.1`** (Enterprise): `POST /api/v1/ai-detection/pro-v2.1`. Adds the YouTube 3-level AI label to the result: `gen_level` (`FULL_GEN` / `PARTIAL_GEN` / `NO_GEN`), `gen_level_ko`, `gen_level_en`, the reason (`gen_reason`, `gen_notes`), per-part AI probabilities for composition & performance, vocals, lyrics and mix & mastering (`gen_evidence`) and a transcribed `lyrics_excerpt`. `final_result` keeps its meaning (binary `real` / `fake`).

### Changed
- **AI Detection model `pro-v2`**: new detection head with fewer false positives on well-known human-made songs (594 held-out tracks: 5.72% → 0.51%). Request and response format are unchanged. No client changes are required.

---

## v1.1.2 (2026-09-28)

### Added
- **Plagiarism `total_scores`**: The plagiarism result now includes a song-level summary, `result.total_scores`, with the same overall similarity percentage shown on the MIPPIA website (`overall_score`), the matched reference track, and a per-category breakdown (`by_category`) with instrument, chord, and rhythm scores per reference track.
- Existing segment-level fields (`signature`, `vocal`, `inst`, `topline`) are unchanged. No client changes are required.

---

## v1.1.1 (2026-02-09)

### Changed
- **Pre-upload system**: Audio files are now uploaded separately via `POST /api/v1/music`, which returns a `musicId`. All analysis endpoints (`ai-detection`, `plagiarism`, `lyric-transcription`) now accept `musicId` instead of direct file upload.
- **Upload Music API**: New endpoint `POST /api/v1/music` for uploading audio files before analysis.
- **Updated Quick Start**: Added upload step to the getting started guide.

### Migration from v1.1
- Replace direct file uploads (`-F "file=@audio.mp3"`) with a two-step process:
  1. Upload file: `POST /api/v1/music` → receive `musicId`
  2. Analyze: `POST /api/v1/{endpoint}` with `{"musicId": "..."}` in JSON body

---

## v1.1 (2026-02-03)

### Added
- **Lyric Transcription API**: `POST /api/v1/lyric-transcription/{model}` — Extract lyrics from audio files using AI-powered speech recognition.
  - 18 languages supported (Korean, English, Chinese, Japanese, Spanish, French, German, Italian, Portuguese, Arabic, Hindi, Thai, Vietnamese, Indonesian, Turkish, Polish, Dutch, Russian)
  - Instrumental track detection
  - Vocal separation using Demucs
  - Language probability detection

---

## v1.0 (2025-12-16)

### Added
- **AI Music Detection**: `POST /api/v1/ai-detection/{model_name}` — Detect AI-generated music with `lite`, `standard`, and `pro` models.
- **Music Plagiarism Detection**: `POST /api/v1/plagiarism/{model_name}` — Compare audio against existing song databases.
- **Lyric Plagiarism Analysis**: `POST /api/v1/lyric-plagiarism/{model_name}` — Semantic similarity analysis for lyrics (100+ languages).
- **Dataset Management**: Custom dataset creation for plagiarism detection.
- **Webhook Integration**: Real-time callback notifications with HMAC-SHA256 signature verification.
- **Documentation**: Getting started guide, authentication, pricing, rate limits, and support resources.

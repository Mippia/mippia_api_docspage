# AI Music Detection 

Detect AI-generated music.

### Endpoint

| Method | URI | Description |
| :--- | :--- | :--- |
| POST | `/api/v1/ai-detection/{model_name}` | Detect AI-generated music |

### Path Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `model_name` | string | Yes | Model to use: `lite`, `standard`, `pro`, `pro-v2`, `pro-v2.1`, `youtube-labeling` (`pro-v2`, `pro-v2.1` and `youtube-labeling` are **Enterprise only**) |

### Request Body

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `musicId` | string | Yes | Unique music identifier, from `[POST] /api/v1/music` or `[POST] /api/v1/video` |

A `musicId` from `[POST] /api/v1/video` works with every model. `youtube-labeling` also analyzes that video for the AI music-video sub-label; the other models use only the audio.

---

## Models

| Model | Processing Time | Description |
| :--- | :--- | :--- |
| `lite` | 30-40 seconds | Single model, fast detection |
| `standard` | 30-40 seconds | Model ensemble, balanced accuracy |
| `pro` | ~1 minute | Model ensemble with detailed classification |
| `pro-v2` | ~15 seconds | AI tracking with role-based detection (**Enterprise only**) |
| `pro-v2.1` | ~1 minute | Role-based detection with the YouTube 3-level AI label, a written reason and a lyrics excerpt (**Enterprise only**) |
| `youtube-labeling` | ~1 minute | YouTube 3-level AI label with sub-labels for AI accompaniment, AI vocals, AI lyrics (reference only) and AI music video (**Enterprise only**) |

> **Updated 2026-12-17 (Suno v6.1, Lyria 4):** request and response format are unchanged for both models.
> - `pro-v2` has a new detection head trained with Lyria 4 tracks. Lyria 4 evaluation tracks: 100% detected (218 tracks, previously 73.85%; 310 tracks from creators not seen in training, previously 73.87%). Suno v6.1: 20 of 20 detected. False positives on human-made tracks did not increase (0 of 502 YouTube tracks; 0.51% of 594 well-known songs, as before), and on a hard set of well-known songs that earlier versions misjudged they went from 10.0% to 6.67%.
> - `pro-v2.1` keeps its own detection heads; its final score includes the new `pro-v2` head (weight 0.1). Lyria 4 evaluation tracks: 99.54% (218) and 99.68% (310) detected. Suno v6.1: 20 of 20 detected, all labeled `FULL_GEN`. No false positives on 502 human-made tracks from YouTube.

> **Updated 2026-12-14:** `pro-v2` now uses a new detection head that cuts false positives on well-known human-made songs (594 held-out tracks: 5.72% → 0.51%). Its request and response format are unchanged.

---

## Request Example

### cURL

```bash
curl https://platform.mippia.com/api/v1/ai-detection/standard \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{"musicId": "YOUR_MUSIC_ID"}'
```

### Python

```python
import requests

url = "https://platform.mippia.com/api/v1/ai-detection/standard"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}
data = {
    "musicId": "YOUR_MUSIC_ID"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

## Response (Initial)

The request is accepted with **HTTP 202** and returns the task identifier only.
Use it to poll `GET /api/v1/task/result/{taskId}` or wait for the callback.

```json
{
  "taskId": "task_20251204052920_xxxxxxx1"
}
```

## Callback Response (Completed - Standard)

```json
{
  "task_id": "task_20251204052920_xxxxxxx1",
  "status": "success",
  "model_type": "standard",
  "completed_at": "2025-12-04T05:30:15Z",
  "result": {
    "audio_filename.mp3": {
      "final_result": {
        "prediction": "real",
        "confidence": 0.9382
      },
      "model_results": [
        {
          "overall_analysis": {
            "prediction": "real",
            "confidence": 0.923
          },
          "config": {
            "model_id": "model_0",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Real/Fake Binary Classification",
            "num_classes": 2,
            "labels": ["real", "fake"]
          }
        },
        {
          "segment_analysis": {
            "prediction": ["real", "real", "real", "real"],
            "confidence": [0.891, 0.912, 0.887, 0.903]
          },
          "overall_analysis": {
            "prediction": "real",
            "confidence": 0.945
          },
          "config": {
            "model_id": "model_1",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Real/Fake Binary Classification",
            "num_classes": 2,
            "labels": ["real", "fake"]
          }
        },
        {
          "segment_analysis": {
            "prediction": ["real", "real", "real", "real"],
            "confidence": [0.876, 0.901, 0.889, 0.912]
          },
          "overall_analysis": {
            "prediction": "real",
            "confidence": 0.934
          },
          "config": {
            "model_id": "model_2",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Real/Fake Binary Classification",
            "num_classes": 2,
            "labels": ["real", "fake"]
          }
        },
        {
          "segment_analysis": {
            "prediction": ["real", "real", "real", "real"],
            "confidence": [0.902, 0.918, 0.895, 0.921]
          },
          "overall_analysis": {
            "prediction": "real",
            "confidence": 0.951
          },
          "config": {
            "model_id": "model_3",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Real/Fake Binary Classification",
            "num_classes": 2,
            "labels": ["real", "fake"]
          }
        }
      ]
    }
  }
}
```

## Callback Response (Completed - Pro)

Pro model includes additional classifiers for detailed analysis:

```json
{
  "task_id": "task_20251204052920_xxxxxxx1",
  "status": "success",
  "model_type": "pro",
  "completed_at": "2025-12-04T05:30:45Z",
  "result": {
    "audio_filename.mp3": {
      "final_result": {
        "prediction": "fake",
        "confidence": 0.8654
      },
      "model_results": [
        {
          "overall_analysis": {
            "prediction": "fake",
            "confidence": 0.876
          },
          "config": {
            "model_id": "model_0",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Real/Fake Binary Classification",
            "num_classes": 2,
            "labels": ["real", "fake"]
          }
        },
        {
          "segment_analysis": {
            "prediction": ["fake", "fake", "ai_cover", "fake"],
            "confidence": [0.712, 0.834, 0.623, 0.789]
          },
          "overall_analysis": {
            "prediction": "fake",
            "confidence": 0.823
          },
          "config": {
            "model_id": "model_4",
            "analysis_focus": "Mixing & Audio Effects",
            "task": "Real/AI-Cover/Fake 3-Class",
            "num_classes": 3,
            "labels": ["real", "ai_cover", "fake"]
          }
        },
        {
          "segment_analysis": {
            "prediction": ["suno_v4", "suno_v4", "suno_v4_5", "suno_v4"],
            "confidence": [0.534, 0.612, 0.489, 0.567]
          },
          "overall_analysis": {
            "prediction": "suno_v4",
            "confidence": 0.634
          },
          "config": {
            "model_id": "model_5",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Detailed Fake Source Classification",
            "num_classes": 6,
            "labels": ["real", "suno_v4", "suno_v4_5", "suno_v4_5_plus", "suno_v5", "other"]
          }
        },
        {
          "segment_analysis": {
            "prediction": ["fake", "fake", "fake", "fake"],
            "confidence": [0.891, 0.912, 0.878, 0.901]
          },
          "overall_analysis": {
            "prediction": "fake",
            "confidence": 0.912
          },
          "config": {
            "model_id": "model_6",
            "analysis_focus": "Waveform & Melody Pattern",
            "task": "Real/AI-Cover/Fake 3-Class",
            "num_classes": 3,
            "labels": ["real", "ai_cover", "fake"]
          }
        }
      ]
    }
  }
}
```

## Callback Response (Completed - Pro-V2)

> **Note:** Pro-V2 is available **only on Enterprise plans**. Contact sales to enable access.

Pro-V2 model uses role-based AI detection (composer, vocalist, engineer) and AI model identification. Unlike other models, the `result` object contains `final_result` and `model_results` directly (no filename key wrapper).

```json
{
  "task_id": "task_20251204052920_xxxxxxx1",
  "status": "success",
  "model_type": "pro-v2",
  "completed_at": "2025-12-04T05:30:20Z",
  "result": {
    "final_result": {
      "prediction": "fake",
      "confidence": 0.99
    },
    "model_results": [
      {
        "segment_analysis": {
          "prediction": ["fake", "fake", "fake", "fake", "fake", "fake"],
          "confidence": [0.9735, 0.9764, 0.9788, 0.97, 0.9848, 0.9775]
        },
        "overall_analysis": {
          "prediction": "fake",
          "confidence": 0.9768
        },
        "config": {
          "model_id": "2label_stage1",
          "analysis_focus": "Waveform & Melody Pattern",
          "task": "Real/Fake Binary Classification",
          "num_classes": 2,
          "labels": ["real", "fake"]
        }
      },
      {
        "overall_analysis": {
          "prediction": "fake",
          "confidence": 0.99
        },
        "config": {
          "model_id": "2label_stage2",
          "analysis_focus": "Waveform & Melody Pattern",
          "task": "Real/Fake Binary Classification",
          "num_classes": 2,
          "labels": ["real", "fake"]
        }
      },
      {
        "segment_analysis": {
          "prediction": [
            ["composer", "vocalist", "engineer"],
            ["composer", "vocalist", "engineer"],
            ["composer", "vocalist", "engineer"],
            ["real"],
            ["composer", "vocalist", "engineer"],
            ["real"]
          ],
          "confidence": [
            {"composer": 0.99, "vocalist": 0.99, "engineer": 0.99},
            {"composer": 0.99, "vocalist": 0.99, "engineer": 0.99},
            {"composer": 0.99, "vocalist": 0.99, "engineer": 0.99},
            {"composer": 0.01, "vocalist": 0.03, "engineer": 0.03},
            {"composer": 0.99, "vocalist": 0.99, "engineer": 0.99},
            {"composer": 0.01, "vocalist": 0.01, "engineer": 0.01}
          ]
        },
        "overall_analysis": {
          "prediction": ["composer", "vocalist", "engineer"],
          "confidence": {
            "composer": 0.99,
            "vocalist": 0.99,
            "engineer": 0.99
          }
        },
        "config": {
          "model_id": "agent_classifier",
          "analysis_focus": "Role-based AI Detection",
          "task": "Per-agent AI Classification",
          "labels": ["composer", "vocalist", "engineer"]
        }
      },
      {
        "overall_analysis": {
          "prediction": "suno",
          "confidence": 0.99,
          "all_probs": {
            "acestep": 0.01,
            "lyria-pro3": 0.01,
            "mureka": 0.01,
            "suno": 0.99,
            "udio": 0.01
          }
        },
        "config": {
          "model_id": "fake_model_classifier",
          "analysis_focus": "AI Model Identification",
          "task": "Fake Model Classification",
          "num_classes": 5,
          "labels": ["acestep", "lyria-pro3", "mureka", "suno", "udio"]
        }
      }
    ]
  }
}
```

## Callback Response (Completed - Pro-V2.1)

> **Note:** Pro-V2.1 is available **only on Enterprise plans**. Contact sales to enable access.

Pro-V2.1 separates vocals from the accompaniment and estimates, for each part of the track, the probability that it was made with generative AI:
**composition & performance**, **vocals**, **lyrics** (the vocals are also transcribed) and **mix & mastering**.
From these it assigns one of the three labels of YouTube's AI labeling policy (`gen_level`) and explains why (`gen_reason`, `gen_notes`).

Like Pro-V2, the `result` object has no filename key wrapper. `final_result` keeps the same meaning as in the other models
(binary `real` / `fake` verdict, threshold 0.5), so existing clients keep working; the label fields are added inside `final_result`, next to `prediction` and `confidence`.
`model_results` contains the same five entries as Pro-V2, followed by a sixth entry `prov21_ensemble`. The example below shows only that last entry.

The example below is illustrative (values are an example of a fully AI-generated song with human-written lyrics, not a real customer result).
The `gen_reason`, `gen_notes`, `gen_evidence.*.verdict` and `lyrics_excerpt` texts are produced by the engine; `gen_reason` and `gen_notes` are written in Korean.

```json
{
  "task_id": "task_20261214120000_Ab12Cd34",
  "status": "success",
  "model_type": "pro-v2.1",
  "completed_at": "2026-12-14T03:00:41.512345+00:00",
  "error": null,
  "status_code": 200,
  "result": {
    "final_result": {
      "prediction": "fake",
      "confidence": 0.8422,
      "gen_level": "FULL_GEN",
      "gen_level_ko": "완전 생성형 AI",
      "gen_level_en": "Fully Gen AI",
      "gen_reason": "작곡·연주(97%)와 보컬(99%) 모두에서 AI 생성 신호가 확인됩니다. 음원 전체를 AI 가 만든 것으로 판단되어 ① 완전 생성형 AI 에 해당합니다. 가사는 사람이 쓴 것으로 보이나(작사 18%), 사람 가사를 넣어 AI 로 생성한 곡도 작곡·연주·보컬이 모두 AI 이므로 ① 에 해당합니다.",
      "gen_notes": [
        "가사(받아쓰기 일부): \"Under the neon lights we're running through the night, holding on to every heartbeat till …\" — 작사 AI 확률 18% → 사람 작사로 판단.",
        "믹스·마스터링에서 AI 처리 흔적이 있습니다(91%). AI 자동 마스터링·음정 보정은 생성형 AI 사용으로 보지 않으므로 분류에는 반영하지 않았습니다.",
        "뮤직비디오 등 영상의 AI 사용 여부는 오디오 판별 범위가 아닙니다."
      ],
      "gen_ai_parts": [
        "작곡·연주",
        "보컬"
      ],
      "gen_evidence": {
        "composer": {
          "p_ai": 0.9731,
          "verdict": "AI"
        },
        "vocalist": {
          "p_ai": 0.9886,
          "verdict": "AI"
        },
        "lyricist": {
          "p_ai": 0.1842,
          "verdict": "사람"
        },
        "engineer": {
          "p_ai": 0.912,
          "verdict": "AI"
        }
      },
      "lyrics_excerpt": "Under the neon lights we're running through the night, holding on to every heartbeat till …"
    },
    "model_results": [
      {
        "overall_analysis": {
          "prediction": "fake",
          "confidence": 0.8422,
          "score_v21": 0.8358,
          "score_v2": 0.8998,
          "v2_alpha": 0.1,
          "roles": {
            "composer": 0.9731,
            "vocalist": 0.9886,
            "lyricist": 0.1842,
            "engineer": 0.912
          },
          "has_vocal": true,
          "vocal_activity": 0.41
        },
        "config": {
          "model_id": "prov21_ensemble",
          "analysis_focus": "v2.1: htdemucs + 9 encoders + DSP -> W3Fuse 8-head ensemble; final = 0.9*v2.1 + 0.1*v2.0, threshold 0.5",
          "task": "Per-part AI probability + YouTube AI label (3 levels)",
          "labels": ["real", "fake"]
        }
      }
    ]
  }
}
```

### 3-Level AI Label (`gen_level`)

| `gen_level` | `gen_level_en` | `gen_level_ko` | Meaning |
| :--- | :--- | :--- | :--- |
| `FULL_GEN` | Fully Gen AI | 완전 생성형 AI | Both the composition & performance and the vocals are AI-generated. A song generated by AI from human-written lyrics is still `FULL_GEN`. For instrumental tracks (no vocals): the composition & performance is AI-generated. |
| `PARTIAL_GEN` | Partly Gen AI | 일부 생성형 AI | Only some of composition & performance / vocals / lyrics are AI-generated. Examples: human accompaniment with an AI voice (AI cover, voice clone); AI accompaniment with a human singer; AI-written lyrics with human composition and vocals. |
| `NO_GEN` | No Gen AI | 생성형 AI 사용 없음 | None of the above parts is AI-generated. AI-assisted mastering and pitch correction (auto-tune) do not count as generative AI under YouTube's definition, so mix & mastering is reported but never changes the label. |

A part counts as AI when its probability is **0.5 or higher**. Probabilities between 0.35 and 0.65 are marked `borderline: true` and a note is added to `gen_notes`.
The use of AI in music videos or other visuals is outside the scope of audio detection.

### Pro-V2.1 Result Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `final_result.prediction` | string | Binary verdict: `fake` (AI-generated) or `real` |
| `final_result.confidence` | float | Confidence of the predicted label (0.0 - 1.0). The underlying AI score is 0.9 × Pro-V2.1 + 0.1 × Pro-V2; the verdict is `fake` when that score is 0.5 or higher |
| `final_result.gen_level` | string | 3-level label: `FULL_GEN`, `PARTIAL_GEN` or `NO_GEN` |
| `final_result.gen_level_ko` | string | Korean name of the label (`완전 생성형 AI`, `일부 생성형 AI`, `생성형 AI 사용 없음`) |
| `final_result.gen_level_en` | string | English name of the label (`Fully Gen AI`, `Partly Gen AI`, `No Gen AI`) |
| `final_result.gen_reason` | string | One-paragraph explanation of the label, quoting the per-part probabilities (Korean) |
| `final_result.gen_notes` | array of string | Additional notes (Korean): a lyrics excerpt with the lyrics verdict, AI mastering traces, borderline warnings, the music-video scope note |
| `final_result.gen_ai_parts` | array of string | Parts judged as AI (Korean part names: `작곡·연주`, `보컬`, `작사`) |
| `final_result.gen_evidence` | object | Per-part evidence, keyed by `composer` (composition & performance), `vocalist` (vocals), `lyricist` (lyrics), `engineer` (mix & mastering) |
| `final_result.gen_evidence.<part>.p_ai` | float or null | Probability that the part is AI-generated (0.0 - 1.0). `null` for `vocalist` and `lyricist` when the track has no vocals |
| `final_result.gen_evidence.<part>.verdict` | string | `AI` or `사람` (human); `해당 없음(보컬 없음)` (not applicable, no vocals) when `p_ai` is null |
| `final_result.gen_evidence.<part>.borderline` | boolean | Present and `true` when `p_ai` is between 0.35 and 0.65 |
| `final_result.lyrics_excerpt` | string | Start of the transcribed lyrics (up to about 90 characters). Empty for instrumental tracks or when the vocals are too quiet to transcribe. The transcription is shown as evidence only and does not change the scores |
| `model_results` | array | The five Pro-V2 entries, then `prov21_ensemble` (`overall_analysis.score_v21`, `score_v2`, `v2_alpha`, per-part `roles`, `has_vocal`, `vocal_activity`) |

Clients should ignore fields they do not know: further fields may be added to the Pro-V2.1 result without notice.

### Pro-V2.1 Accuracy and Limits

Measured on held-out songs under production conditions:

| Correct label | Tracks | Accuracy |
| :--- | :--- | :--- |
| `FULL_GEN` | 5,116 | 99.5% |
| `NO_GEN` | 3,075 | 99.1% |
| `PARTIAL_GEN` – human accompaniment + AI vocals | 386 | 92.5% |
| `PARTIAL_GEN` – AI covers | 104 | 95.2% |

- **AI accompaniment + human vocals** is usually labeled `FULL_GEN` instead of `PARTIAL_GEN` in this version.
- **AI lyrics + human composition and vocals** cannot yet be measured for lack of reliably labeled data (no human song was mislabeled because of its lyrics).
- Results are deterministic: the same audio file always gets the same scores and label. Parts near the threshold (between 0.35 and 0.65) are flagged with `borderline` and a note, because a small change in the audio (another encoding or edit of the same song) can move them across 0.5.

## Callback Response (Completed - YouTube Labeling)

> **Note:** YouTube Labeling is available **only on Enterprise plans**. Contact sales to enable access.

`youtube-labeling` assigns one of the three labels of YouTube's AI labeling policy (`gen_level`) to a track, explains why (`gen_reason`) and reports four sub-labels: **AI accompaniment**, **AI vocals**, **AI lyrics** and **AI music video**.
It separates the vocals from the accompaniment and analyzes ten 10-second windows spread across the whole track. Windows with and without vocals are compared: for example, a track whose AI score drops only where the vocals come in is read as human vocals over an AI accompaniment.

How it differs from Pro-V2.1:

- **The label depends on the accompaniment, the vocals and the music video only.** The lyrics get an AI probability, but it is shown for reference only and never changes `gen_level`.
- **There is no "undecided" result.** Every sub-label carries a confidence between 0.5 and 1.0.

The request is the same as for the other models (`{"musicId": "..."}`). Like Pro-V2 and Pro-V2.1, the `result` object has no filename key wrapper, and the label fields are inside `final_result`, next to `prediction` and `confidence`.

The music-video sub-label needs the video. Upload the music video with [`POST /api/v1/video`](upload-video.md) instead of `POST /api/v1/music`, and send the `musicId` it returns. The request does not change:

```bash
curl https://platform.mippia.com/api/v1/ai-detection/youtube-labeling \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{"musicId": "MUSIC_ID_FROM_VIDEO_UPLOAD"}'
```

For a `musicId` from `POST /api/v1/music`, `sub_labels.ai_mv` is `{"ai": null, "note": "영상 미입력(오디오만 판정)"}` (video not provided, audio judged only) and the label is decided from the audio alone. With a video, it looks like this:

```json
{
  "ai_mv": {
    "ai": false,
    "p_ai": 0.073,
    "confidence": 0.927,
    "frames": 54
  }
}
```

The example below is illustrative (a human-made accompaniment with an AI-generated voice, no music video; not a real customer result). Its shape follows a real result; long arrays are shortened.
The `gen_reason`, `gen_ai_parts`, `by` and `note` texts are produced by the engine in Korean.

```json
{
  "task_id": "task_20261218120000_Yt12Lb34",
  "status": "success",
  "model_type": "youtube-labeling",
  "completed_at": "2026-12-18T03:00:41.512345+00:00",
  "error": null,
  "status_code": 200,
  "result": {
    "final_result": {
      "prediction": "fake",
      "confidence": 0.912,
      "gen_level": "PARTIAL_GEN",
      "gen_level_ko": "일부 생성형 AI",
      "gen_reason": "보컬에서 AI 생성 신호가 확인되고(91%) 반주는 사람이 만든 것으로 보입니다(AI 3%). 사람 반주에 AI 보컬을 입힌 곡으로 판단되어 ② 일부 생성형 AI 에 해당합니다.",
      "gen_ai_parts": ["보컬"],
      "sub_labels": {
        "ai_backing": {
          "ai": false,
          "p_ai": 0.031,
          "confidence": 0.969,
          "by": "-"
        },
        "ai_vocal": {
          "ai": true,
          "p_ai": 0.912,
          "confidence": 0.912,
          "vocal_windows": 7
        },
        "ai_lyrics": {
          "ai": false,
          "p_ai": 0.184,
          "confidence": 0.816,
          "by": "v2.1 작사 헤드",
          "reference_only": true
        },
        "ai_mv": {
          "ai": null,
          "note": "영상 미입력(오디오만 판정)"
        }
      },
      "gen_windows": { /* per-window values; layout may change */ },
      "prov21": {
        "prediction": "fake",
        "confidence": 0.874,
        "gen_level": "PARTIAL_GEN",
        "lyrics_excerpt": "..."
      }
    },
    "model_results": [
      /* the Pro-V2.1 model entries (2label_stage1, 2label_stage2, agent_classifier,
         fake_model_classifier, prov2_ensemble, prov21_ensemble), then: */
      {
        "overall_analysis": {
          "prediction": "fake",
          "confidence": 0.912,
          "gen_level": "PARTIAL_GEN",
          "ai_parts": ["보컬"],
          "ai_backing_p": 0.031,
          "ai_vocal_p": 0.912,
          "ai_lyrics_p": 0.184,
          "ai_mv_p": null
        },
        "config": {
          "model_id": "youtube_label",
          "task": "YouTube AI label (FULL_GEN / PARTIAL_GEN / NO_GEN) + sub-labels",
          "labels": ["FULL_GEN", "PARTIAL_GEN", "NO_GEN"]
        }
      }
    ]
  }
}
```

### YouTube Labeling: Label Meanings (`gen_level`)

| `gen_level` | English name | `gen_level_ko` | Meaning |
| :--- | :--- | :--- | :--- |
| `FULL_GEN` | Fully Gen AI | 완전 생성형 AI | The accompaniment is AI-generated, and the vocals are AI-generated too (or the track has no vocals). |
| `PARTIAL_GEN` | Partly Gen AI | 일부 생성형 AI | Not `FULL_GEN`, but at least one of the accompaniment, the vocals and the music video is AI-generated. Examples: human accompaniment with an AI voice (AI cover, voice clone); AI accompaniment with a human singer; human-made audio with an AI-generated music video. |
| `NO_GEN` | No Gen AI | 생성형 AI 사용 없음 | None of the accompaniment, the vocals and the music video is AI-generated. |

- AI lyrics (`sub_labels.ai_lyrics`) are reported for reference only and never change the label. They will count only after they have been validated on enough reliably labeled real data.
- A sub-label counts as AI when `ai` is `true`. A sub-label that was not judged (`ai: null`) counts as not AI.

### YouTube Labeling: Result Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `final_result.prediction` | string | Binary verdict: `fake` (AI-generated) or `real` |
| `final_result.confidence` | float | Confidence of the predicted label (0.0 - 1.0) |
| `final_result.gen_level` | string | 3-level label: `FULL_GEN`, `PARTIAL_GEN` or `NO_GEN` |
| `final_result.gen_level_ko` | string | Korean name of the label. There is no English name field; use the table above |
| `final_result.gen_reason` | string | Explanation of the label (Korean). With a music video it also states the music-video verdict |
| `final_result.gen_ai_parts` | array of string | Parts judged as AI, in Korean: `반주` (accompaniment), `보컬` (vocals), `MV` (music video). Lyrics are never listed |
| `final_result.sub_labels` | object | The four sub-labels: `ai_backing` (accompaniment), `ai_vocal` (vocals), `ai_lyrics` (lyrics, reference only), `ai_mv` (music video) |
| `final_result.sub_labels.<name>.ai` | boolean or null | `true` if judged AI-generated, `false` if judged human. `null` if not judged: `ai_vocal` and `ai_lyrics` for instrumental tracks, `ai_mv` without a music video |
| `final_result.sub_labels.<name>.p_ai` | float | Probability that the part is AI-generated (0.0 - 1.0). Absent when `ai` is `null` |
| `final_result.sub_labels.<name>.confidence` | float | Confidence of the sub-label verdict (0.5 - 1.0). Absent when `ai` is `null` |
| `final_result.sub_labels.<name>.note` | string | Present when `ai` is `null`; says why (Korean): `보컬 없음(연주곡)` (no vocals, instrumental), `보컬 없음` (no vocals), `영상 미입력(오디오만 판정)` (no video, audio judged only), `프레임 추출 실패` (video frames could not be read) |
| `final_result.sub_labels.<name>.by` | string | Which rule decided the verdict (Korean), where applicable |
| `final_result.sub_labels.ai_vocal.vocal_windows` | integer | Number of 10-second windows with vocals (a track with fewer than 2 is treated as having no vocals) |
| `final_result.sub_labels.ai_lyrics.reference_only` | boolean | Always `true`: the lyrics verdict does not change `gen_level` |
| `final_result.sub_labels.ai_mv.frames` | integer | Number of video frames analyzed (with a music video) |
| `final_result.prov21` | object | The Pro-V2.1 verdict for the same audio, for reference: `prediction`, `confidence`, `gen_level` and `lyrics_excerpt` (transcribed lyrics). It does not change `gen_level` |
| `final_result.gen_windows` | object | Per-window values of the ten 10-second windows (`win_start` in seconds, and the scores behind each sub-label). Its layout may change; clients should not depend on it |
| `model_results` | array | One entry per model: the Pro-V2.1 entries (see [Pro-V2.1](#callback-response-completed-pro-v2-1)), then `youtube_label`, whose `overall_analysis` repeats the label and the per-part probabilities (`ai_backing_p`, `ai_vocal_p`, `ai_lyrics_p`, `ai_mv_p`) |

Clients should ignore fields they do not know: further fields may be added without notice.

### YouTube Labeling: Accuracy and Limits

Measured on data that was not used for training:

| Evaluation set | Result |
| :--- | :--- |
| 1,819 validation tracks, 5-fold cross-validation grouped by source | Error 0.44% overall: human accompaniment + human vocals 0.58%, AI accompaniment + AI vocals 0.13%, AI accompaniment + human vocals 0.50%, **human accompaniment + AI vocals 1.53%**, AI instrumentals 0% |
| 502 human-made tracks from YouTube | Accompaniment wrongly judged AI: 3 (0.60%); vocals wrongly judged AI: 6 of 494 tracks with vocals (1.21%) |
| 54 real AI covers (RVC, so-vits-svc; 2023-2024) | AI vocals detected: 48 of 54 |
| 310 Lyria 4 tracks (creators not seen in training) | AI accompaniment 310 of 310; AI vocals 261 of 264; `FULL_GEN` 307 of 310 (99.0%) |
| 20 Suno v6.1 tracks | `FULL_GEN` 20 of 20 |
| Music videos (video supplied) | 60 of 64 AI-generated videos detected; 1 of 100 human-made videos wrongly judged AI |

- **Human accompaniment + AI vocals (AI covers)** has the highest error rate in this version. We keep collecting real cases to improve it.
- **AI accompaniment + human vocals**: few real examples exist, so this case is measured mostly on validation tracks.
- **Suno v6.1**: the sample is small (20 tracks).
- **AI lyrics** are reference only (see above).
- **Music video**: judged only when the track was uploaded with `POST /api/v1/video` (mp4, mov, webm, mkv or avi, up to 2 GB; links are not accepted); the model looks at one frame every 4 seconds, up to 150 frames (the first 10 minutes).
- For probabilities near the threshold (0.35 - 0.65), check `confidence` before acting on the label.

## Result Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `task_id` | string | Unique task identifier |
| `status` | string | Task status: `pending`, `processing`, `success`, `failure` |
| `model_type` | string | Model used for detection |
| `completed_at` | string | ISO 8601 completion timestamp |
| `result` | object | Detection results keyed by filename |

### Result Structure

For `lite`, `standard`, `pro`: the result is an object where the **key** is the audio filename and the **value** contains `final_result` and `model_results`.

For `pro-v2`: the result object contains `final_result` and `model_results` directly (no filename key).

For `pro-v2.1`: the result object contains `final_result` and `model_results` directly (no filename key); the 3-level label fields are inside `final_result`. See "Pro-V2.1 Result Fields" above.

For `youtube-labeling`: the result object contains `final_result` and `model_results` directly (no filename key); the 3-level label and the sub-labels are inside `final_result`. See "YouTube Labeling: Result Fields" above.

| Field | Type | Description |
| :--- | :--- | :--- |
| `final_result` | object | Aggregated prediction from all Real/Fake binary classification models |
| `model_results` | array | Individual results from each model in the ensemble |

### Final Result Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `prediction` | string | Final aggregated prediction: `real` or `fake` |
| `confidence` | float | Final confidence score (0.0 - 1.0) |

### Model Result Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `segment_analysis` | object | Results from analyzing individual segments (optional) |
| `overall_analysis` | object | Final prediction for the entire audio |
| `config` | object | Model configuration and metadata |

### Config Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `model_id` | string | Unique model identifier (e.g., `model_0`, `model_1`) |
| `analysis_focus` | string | What the model analyzes (see Analysis Focus below) |
| `task` | string | Classification task type |
| `num_classes` | integer | Number of output classes |
| `labels` | array | Possible prediction labels |

### Analysis Focus

| Focus | Description |
| :--- | :--- |
| Waveform & Melody Pattern | Analyzes audio waveform characteristics and melodic patterns |
| Mixing & Audio Effects | Analyzes mixing techniques and audio effect signatures |
| Role-based AI Detection | Analyzes AI involvement by musical role (composer, vocalist, engineer) |
| AI Model Identification | Identifies which AI model was used to generate the audio |

### Analysis Result Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `segment_analysis` | object | Results from analyzing individual segments of the audio |
| `segment_analysis.prediction` | array | Prediction for each audio segment |
| `segment_analysis.confidence` | array | Confidence score for each segment |
| `overall_analysis` | object | Final prediction considering the entire song structure |
| `overall_analysis.prediction` | string | Final aggregated prediction |
| `overall_analysis.confidence` | float | Final confidence score (0.0 - 1.0) |

### Classification Labels

| Task | Labels |
| :--- | :--- |
| Real/Fake Binary | `real`, `fake` |
| 3-Class | `real`, `ai_cover`, `fake` |
| Detailed Fake Source | `real`, `suno_v4`, `suno_v4_5`, `suno_v4_5_plus`, `suno_v5`, `other` |
| Role-based AI | `real`, `composer`, `vocalist`, `engineer` |
| AI Model Identification | `real`, `acestep`, `lyria-pro3`, `mureka`, `suno`, `udio` |

## Notes

- **Supported formats**: mp3, wav, flac, m4a, aac, ogg
- **Final Result**: Weighted average of all Real/Fake binary classification models for a single consolidated prediction
- **Segment Analysis**: Analyzes each segment of the audio independently to detect localized AI artifacts
- **Overall Analysis**: Considers the entire song structure and aggregates segment results for final prediction
- **Model Results**: Each element in the `model_results` array represents one model's analysis
- **Pro-V2 Role Detection**: The agent classifier detects AI involvement by musical role (composer, vocalist, engineer). For segment-level analysis, prediction is an array of arrays where each segment contains detected roles (or `["real"]` if no AI detected). Confidence provides per-role probabilities for each segment.
- **Pro-V2 AI Model Identification**: The fake model classifier identifies which AI model likely generated the audio (acestep, lyria-pro3, mureka, suno, udio). Probabilities are scaled by the overall fake confidence — if the track is predicted as real, all model probabilities will be near zero.

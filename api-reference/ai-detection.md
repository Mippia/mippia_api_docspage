# AI Music Detection 

Detect AI-generated music.

### Endpoint

| Method | URI | Description |
| :--- | :--- | :--- |
| POST | `/api/v1/ai-detection/{model_name}` | Detect AI-generated music |

### Path Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `model_name` | string | Yes | Model to use: `lite`, `standard`, `pro`, `pro-v2`, `pro-v2.1` (`pro-v2` and `pro-v2.1` are **Enterprise only**) |

### Request Body

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `musicId` | string | Yes | Unique music identifier, uploaded via `[POST] /api/v1/music` endpoint |

---

## Models

| Model | Processing Time | Description |
| :--- | :--- | :--- |
| `lite` | 30-40 seconds | Single model, fast detection |
| `standard` | 30-40 seconds | Model ensemble, balanced accuracy |
| `pro` | ~1 minute | Model ensemble with detailed classification |
| `pro-v2` | ~15 seconds | AI tracking with role-based detection (**Enterprise only**) |
| `pro-v2.1` | ~1 minute | Role-based detection with the YouTube 3-level AI label, a written reason and a lyrics excerpt (**Enterprise only**) |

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
  "taskId": "task_20251204052920_J8uNdq5z"
}
```

## Callback Response (Processing)

```json
{
  "task_id": "task_20251204052920_J8uNdq5z",
  "status": "processing",
  "result": null,
  "model_type": "standard"
}
```

## Callback Response (Completed - Standard)

```json
{
  "task_id": "task_20251204052920_J8uNdq5z",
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
  "task_id": "task_20251204052920_J8uNdq5z",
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
  "task_id": "task_20251204052920_J8uNdq5z",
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

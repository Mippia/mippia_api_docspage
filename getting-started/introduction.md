
## What You Can Do

MIPPIA API provides music analysis capabilities for detecting AI-generated music, identifying plagiarism, and analyzing lyric similarity.



- **AI Detection** – Identify whether a track was AI-generated or human-created
- **Plagiarism Detection** – Compare tracks against music datasets
- **Lyric Transcription** – Extract lyrics from audio with AI-powered speech recognition (18 languages)
- **Lyric Plagiarism Analysis** – Detect semantic similarity between lyrics in 100+ languages
- **Audio Fingerprinting** – Register tracks and check whether a new upload duplicates one

Upload an audio file with `POST /api/v1/music`, or a music video with `POST /api/v1/video`, to get a `musicId`. Every analysis takes that `musicId`.

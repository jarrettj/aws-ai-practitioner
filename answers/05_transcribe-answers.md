# AWS AI Practitioner - Transcribe Answers

---

## Q61: D - both B and C
**Explanation:** Both start_transcription_job and create_transcription_job (for SageMaker) create transcription jobs.

**Note:** The API has evolved; transcribe_media was deprecated in favor of start_transcription_job.

---

## Q62: A - Speaker Diarization
**Explanation:** Speaker Diarization labels different speakers with Speaker 1, Speaker 2, etc. Essential for multi-speaker scenarios.

**How it works:**
- Identifies speaker changes
- Labels speakers consistently
- Creates speaker-specific transcripts

---

## Q63: B - Domain Adaptation
**Explanation:** Domain Adaptation trains models on domain-specific terminology (medical, legal, technical).

**Use case:** Medical transcripts with drug names, procedures, etc.

---

## Q64: A - HIPAA-Eligible Services
**Explanation:** HIPAA-eligible services require signed BAA and enable secure healthcare data processing.

**Compliance essentials:**
- Signed BAA
- Encryption at rest/in transit
- Access controls
- Audit logging

---

## Q65: A - Vocabulary Customization
**Explanation:** Vocabulary Customization adds domain-specific terms, improves accuracy for specialized jargon.

**How to use:**
- Create custom vocabulary
- Add words/acronyms
- Set weights for preferred terms

---

## Q66: A - Streaming Transcription
**Explanation:** Streaming Transcription provides real-time captions as audio is being recorded/streamed.

**Use case:** Live webinars, real-time transcription.

---

## Q67: A - Language Identification
**Explanation:** Language Identification automatically detects the language in audio files.

**Why it matters:**
- Auto-route to correct language model
- Supports 50+ languages
- Improves accuracy

---

## Q68: A - Punctuation
**Explanation:** Punctuation is an optional feature that adds proper punctuation to transcripts.

**Benefits:**
- Readable transcripts
- Professional quality
- Searchable text

---

## Q69: A - Subtitle Generation
**Explanation:** Subtitle Generation creates downloadable subtitle files (SRT, VTT) for video content.

**Use case:** YouTube videos, training videos, compliance (e.g., ADA).

---

## Q70: D - All of the above
**Explanation:** Improving transcription accuracy involves:
- Using domain adaptation for specialized terminology
- Ensuring good audio quality (minimal noise, clear recording)
- Adding custom vocabulary for domain-specific terms

**Best practice:** Combination approach is most effective.

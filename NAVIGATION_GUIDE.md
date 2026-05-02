# AWS AI Practitioner - Question Navigation Guide

---

## 📚 Quick Navigation

**Use this file to navigate between question files efficiently.**

---

## Table of Contents

| Topic | File | Questions |
|-------|------|-----------|
| **Core AI Services** | [`/questions/01_core-questions.md`](01_core-questions.md) | Q1-8 |
| **Fundamentals + Bedrock** | [`/questions/02_bedrock-questions.md`](02_bedrock-questions.md) | Q9-17 |
| **Rekognition** | [`/questions/03_rekognition-questions.md`](03_rekognition-questions.md) | Q41-50 |
| **Comprehend** | [`/questions/04_comprehend-questions.md`](04_comprehend-questions.md) | Q51-60 |
| **Transcribe** | [`/questions/05_transcribe-questions.md`](05_transcribe-questions.md) | Q61-70 |
| **Textract** | [`/questions/06_textract-questions.md`](06_textract-questions.md) | Q71-80 |
| **Polly** | [`/questions/07_polly-questions.md`](07_polly-questions.md) | Q81-90 |
| **Answers** | [`/answers/`](../answers/) | All above |
| **Forecasts/ETL** | [`/aws-pra/`](../aws-pra/) | Advanced topics |

---

## 📊 Service Interconnections

### **Natural Language Processing**
**Core Services:**

| Service | Feature | Related Service |
|---------|---------|----------------|
| [Comprehend](04_comprehend-questions.md) | Sentiment analysis | [Transcribe](05_transcribe-questions.md) |
| [Comprehend](04_comprehend-questions.md) | Entity detection | [Bedrock](02_bedrock-questions.md) (LLM-based) |
| [Transcribe](05_transcribe-questions.md) | Speech-to-text | [Comprehend](04_comprehend-questions.md) (sentiment) |
| [Polly](07_polly-questions.md) | Text-to-speech | [Comprehend](04_comprehend-questions.md) (output) |

**Use Case Flow:**
```
Audio → Transcribe → Comprehend → Polly
    ↓         ↓          ↓          ↓
  File    Transcript    Text    Voice
```

---

### **Computer Vision**
| Service | Feature | Related Service |
|---------|---------|----------------|
| [Rekognition](03_rekognition-questions.md) | Image analysis | Bedrock (VLMs) |

---

### **Document Processing Pipeline**
```
PDF/Image → Textract → Comprehend → Bedrock → Output
   ↓          ↓          ↓          ↓
  Extract   Classify    Summarize  Generate
```

---

### **Foundation Models Integration**
- **Bedrock** → Access models (Claude, Llama) → **Textract** + **Comprehend** → **Output services**

**Bedrock + Comprehend Example:**
1. Bedrock LLM generates answer
2. Comprehend analyzes sentiment
3. Polly outputs to voice

---

## 🔄 Study Paths

### **For AWS AI Practitioner Exam**

1. Start here → [`01_core-questions.md`](01_core-questions.md)
2. Understand service capabilities
3. Identify use cases
4. Practice with mock exam

### **For ML Specialty**

1. Start here → [`01_core-questions.md`](01_core-questions.md)
2. Master SageMaker workflows
3. Practice model lifecycle
4. Move to advanced topics

---

## 📝 Notes

### **Adding Content**
When adding new questions:
1. Update this navigation file
2. Update the index file
3. Add cross-references as needed

### **Daily Updates**
See [../aws-pra/README.md](../aws-pra/README.md) for automated checks.

---

## 🎯 Quick Reference

**Need help with:**
- **Service selection?** → Check [`01_core-questions.md`](01_core-questions.md)
- **Advanced workflows?** → [`../aws-pra/05_forecast-ground-truth.md`](../aws-pra/05_forecast-ground-truth.md)
- **Model deployment?** → [`../aws-pra/03_sagemaker-deploy.md`](../aws-pra/03_sagemaker-deploy.md)

**Need to:**
- Add new files? → Update this file + index
- Fix outdated content? → Git hooks check automatically
- Track progress? → Check completion checkboxes

---

## 🏃 Navigation Tips

- **Keyboard:** Use `ctrl+f` to search files
- **External:** Use browser to jump between links
- **Study:** Start at core questions, then explore service-specific files
- **Review:** Always check answers folder after questions

---

*Last updated: May 2, 2026*

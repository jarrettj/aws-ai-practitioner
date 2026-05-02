# AWS AI Services - Complete Study Summary
## Services Beyond Core Coverage

---

## 1. Amazon Rekognition - Computer Vision 🖼️

### Key Capabilities

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Image Analysis** | Detect objects, scenes, text | Content moderation |
| **Celebrity Recognition** | Identify celebrities | Event management |
| **Face Detection** | Find faces in images | Security apps |
| **Facial Analysis** | Attributes (age, emotions) | Customer analytics |
| **Face Comparison** | Check if face is same person | Access control |
| **Text Detection** | Extract text from images | OCR automation |
| **Celebrity Recognition** | Identify celebrities | Event management |
| **Healthcare** | Medical imaging analysis | Hospital workflows |
| **Vehicle Recognition** | Vehicle detection, count | Traffic monitoring |

### AWS CLI Examples

```bash
# Analyze image
aws rekognition detect-collections list-collections

# Detect labels
aws rekognition detect-labels \
  --image-locations \
  --max-faces 5

# Compare faces
aws rekognition compare-faces \
  --image \
  --source-face-image \
  --face-detection \
  --index-id \
  --index-spatial-location
```

### Common Exam Questions

**Q1: A retail store wants to count customers in different areas of their store and identify their gender. Which Rekognition operation would they use?**

- **Detect Labels** - Yes ✓
- **Face Detection** - No (needs face images)
- **Celebrities** - No
- **Text Detection** - No

**Q2: A security company needs to detect when unauthorized faces enter their facility. Which Rekognition feature is essential?**

- **Face Comparison API** - Yes ✓
- **Image Analysis** - No
- **Scene Detection** - No
- **Object Counting** - No

---

## 2. Amazon Comprehend - Natural Language Processing 📝

### Key Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Sentiment Analysis** | Detect positive/negative emotion | Customer reviews |
| **Entity Recognition** | Identify people, places, organizations | Customer support |
| **Language Detection** | Detect language of text | International apps |
| **Keyword Extraction** | Find important words in text | Search optimization |
| **Phrase Extraction** | Extract key phrases | Content analysis |
| **Key Phrase Extraction** | Summarize document topics | Document organization |
| **Topic Modeling** | Automatically determine topics | News categorization |
| **Custom Entity Recognition** | Train custom entity types | Industry-specific |
| **Relationship Extraction** | Extract relationships between entities | Knowledge graphs |

### AWS CLI Example

```python
import boto3

comprehend = boto3.client('comprehend', region_name='us-east-1')

response = comprehend.detect_sentiment(
    Text='I love the new product, it works perfectly!',
    LanguageCode='en'
)

print(response['Sentiment'])  # POSITIVE
```

### Common Exam Questions

**Q1: A customer support app wants to automatically categorize incoming tickets as "complaint," "inquiry," or "urgent." Which Comprehend feature is best?**

- **Topic Modeling** - Yes ✓
- **Sentiment Analysis** - No
- **Entity Recognition** - No
- **Language Detection** - No

**Q2: A healthcare app wants to extract drug names, dosages, and patient conditions from patient notes. Which feature is essential?**

- **Entity Recognition** - Yes ✓
- **Sentiment Analysis** - No
- **Text Classification** - No
- **Key Phrase Extraction** - No

---

## 3. Amazon Transcribe - Speech Recognition 🎙️

### Core Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Speech-to-Text** | Convert speech to text | Call center automation |
| **Multi-speaker** | Distinguish different speakers | Meeting transcription |
| **Language Identification** | Detect language automatically | International support |
| **Vocabulary Customization** | Add custom vocabulary | Technical terms |
| **Domain Adaptation** | Train on domain-specific speech | Medical/financial |
| **Speaker Diarization** | Label speakers | Podcast transcription |
| **Punctuation** | Add punctuation to transcript | Professional transcripts |
| **Subtitle Generation** | Create subtitles | Video content |

### AWS CLI Example

```python
import boto3

transcribe = boto3.client('transcribe', region_name='us-east-1')

response = transcribe.transcribe_media(
    Media={'MediaFileUri': 's3://my-bucket/audio.mp3'}
)

print(response['Transcript'])
```

### Common Exam Questions

**Q1: A call center wants to automatically transcribe customer calls and detect customer sentiment. Which service combination?**

- **Transcribe + Comprehend** - Yes ✓
- **Transcribe + Polly** - No
- **Transcribe + Rekognition** - No
- **Polly + Comprehend** - No

**Q2: A healthcare app needs to transcribe patient-doctor conversations. Which Transcribe feature is essential for HIPAA compliance?**

- **HIPAA-Eligible BAAs** - Yes ✓
- **Speaker Diarization** - No
- **Multi-language** - No
- **Custom vocabulary** - No

---

## 4. Amazon Textract - Document Analysis 📄

### Key Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Form Detection** | Extract form data | Insurance claims |
| **Table Extraction** | Extract tables from documents | Financial reports |
| **ID Document Detection** | Read ID cards, passports | KYC processes |
| **Handwriting Recognition** | Process handwritten notes | Medical notes |
| **Key-Value Extraction** | Extract key-value pairs | Invoice processing |
| **Document Layout Analysis** | Understand document structure | Legal documents |

### AWS CLI Example

```python
import boto3

textract = boto3.client('textract', region_name='us-east-1')

response = textract.start_document_analysis(
    DocumentLocation={'Bucket': 'docs', 'Name': 'invoice.pdf'}
)

# Extract tables
tables = response['Blocks']
```

### Common Exam Questions

**Q1: A finance company needs to extract payment amounts from invoices and payment dates from banking documents. Which Textract capability is essential?**

- **Key-Value Extraction** - Yes ✓
- **Table Extraction** - Yes ✓
- **Handwriting Recognition** - No
- **Celebrity Recognition** - No

**Q2: A government agency needs to automatically fill out forms from scanned documents. Which Textract feature is MOST important?**

- **Form Detection** - Yes ✓
- **Table Extraction** - No
- **ID Detection** - No
- **Language Detection** - No

---

## 5. Amazon Polly - Text-to-Speech 🗣️

### Voice Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Neural Voices** | High-quality neural voices | Customer service |
| **Multilingual** | 70+ languages | International apps |
| **SSML Support** | Speech Synthesis Markup Language | Voice customization |
| **Customization** | Upload audio samples | Brand voice |
| **Voice Clones** | Clone voices programmatically | Personalized messages |
| **Streamed Synthesis** | Generate and play in real-time | Phone systems |
| **Pricing Models** | Character or streaming | Cost optimization |

### AWS CLI Example

```python
import boto3

polly = boto3.client('polly', region_name='us-east-1')

response = polly.synthesize_speech(
    OutputFormat='mp3',
    Text='Welcome back, I will be happy to help you today!'
)

# Save audio file
import base64
audio_data = base64.b64decode(response['AudioStream'].read())
```

### Common Exam Questions

**Q1: A call center wants to automatically welcome callers and guide them through self-service options. Which Polly feature is essential?**

- **Streamed Synthesis** - Yes ✓
- **Neural Voices** - Yes ✓
- **Custom Voice** - No
- **Voice Cloning** - No

**Q2: An international app wants to support voice output in multiple languages. Which Polly capability is most important?**

- **70+ Language Support** - Yes ✓
- **Neural Voices** - No
- **Custom Voices** - No
- **SSML Support** - No

---

## 6. AWS Ground Truth - Data Labeling 🏷️

### Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Human Labeling** | Hire and manage workers | Training data |
| **SageMaker Ground Truth** | UI for labeling | Image annotation |
| **Auto Labeling** | Pre-label with models | Faster labeling |
| **Review and Rejection** | Human-in-the-loop | Quality control |
| **Pricing** | Per-label cost | Budget planning |

### Common Exam Questions

**Q1: A company wants to create training data for a Rekognition model. They want fast, accurate labeling with minimal upfront costs. Which solution?**

- **SageMaker Ground Truth** - Yes ✓
- **Manual labeling** - No
- **Comprehend** - No
- **Forecast** - No

---

## 7. AWS Forecast - Time-Series Forecasting 📊

### Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Demand Forecasting** | Predict future demand | Supply chain |
| **Time-series Analysis** | Identify trends | Sales forecasting |
| **AutoML** | Select best algorithm | Model optimization |
| **Caching** | Fast predictions | Real-time serving |
| **Monitoring** | Track model accuracy | Performance tracking |

### Common Exam Questions

**Q1: A retail company wants to predict inventory needs for next quarter based on historical sales data. Which AWS service?**

- **AWS Forecast** - Yes ✓
- **Comprehend** - No
- **Transcribe** - No
- **Polly** - No

---

## Comparison Chart: AWS AI Services

| Service | Modality | Primary Use | Key Feature |
|---------|----------|-------------|-------------|
| Bedrock | Text/Generation | Foundation models | Multi-provider LLM |
| Rekognition | Visual | Image/video analysis | Object/face detection |
| Comprehend | Text | NLP analysis | Sentiment/Entities |
| Transcribe | Audio | Speech-to-text | Multi-speaker |
| Textract | Documents | Data extraction | Tables/forms |
| Polly | Text→Speech | Voice output | Neural voices |
| Forecast | Time-series | Predictive analytics | AutoML |
| Ground Truth | Data labeling | Training data | Human-in-the-loop |

---

## Study Checklist

- [ ] Read AWS documentation for each service
- [ ] Complete practice questions for each
- [ ] Understand pricing models
- [ ] Know HIPAA compliance requirements
- [ ] Practice API examples
- [ ] Create flashcards for each service

---

## Quick Reference: Service Identification

| Need | AWS Service |
|------|-------------|
| Chatbot | Lex |
| Image analysis | Rekognition |
| Sentiment analysis | Comprehend |
| Speech-to-text | Transcribe |
| Table extraction | Textract |
| Text-to-speech | Polly |
| Foundation models | Bedrock |
| Time-series prediction | Forecast |
| Data labeling | Ground Truth |

---

*Last Updated: Today*
*Total Services Covered: 8*
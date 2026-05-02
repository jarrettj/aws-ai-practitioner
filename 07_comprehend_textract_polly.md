# AWS AI Services - Practice Questions (Additional Services)

---

## Amazon Rekognition Questions

### Question 1: Computer Vision Basics

**A security company wants to detect faces in surveillance footage and identify when unauthorized persons enter their facility. Which Rekognition feature should they use?**

A. Celebrity Recognition  
B. Face Comparison  
C. Image Analysis  
D. Object Detection

<details><summary><strong>Answer: B - Face Comparison</strong></summary>

**Why B?** Face Comparison API can verify if a detected face matches an authorized person's database.

**Key Points:**
- **Face Comparison** = Identify if face is same person
- **Image Analysis** = General object/scene detection
- **Celebrity** = Recognize famous people  
- **Object Detection** = Find objects in images

**Exam Tip:** For security/access control, use Face Comparison API
</details>

---

### Question 2: Retail Analytics

**A retail chain wants to count customers in their store and identify their emotions. Which Rekognition operation?**

A. Detect Labels  
B. Face Analysis  
C. Compare Faces  
D. Search Collections

<details><summary><strong>Answer: A - Detect Labels</strong></summary>

**Why A?** Detect Labels can identify people, emotions, age ranges, and count customers.

**Key Points:**
- **Labels** = People, emotions, objects, scenes
- **Face Analysis** = Face attributes only (no count)
- **Compare** = Match specific face

**Exam Tip:** Use Detect Labels for general scene + people analysis
</details>

---

### Question 3: Document Text Extraction

**A customer service app wants to extract text from customer-submitted photos of driver's licenses or documents. Which feature?**

A. Text Detection  
B. Handwriting Analysis  
C. Form Detection  
D. ID Document Detection

<details><summary><strong>Answer: D - ID Document Detection</strong></summary>

**Why D?** Textract with ID Document Detection extracts data from driver's licenses, passports.

**Key Points:**
- **ID Detection** = Driver's licenses, passports
- **Form Detection** = Structured data from forms
- **Text Detection** = General text

**Exam Tip:** Textract + ID Detection = Document verification
</details>

---

## Amazon Comprehend Questions

### Question 4: Sentiment Analysis

**A customer feedback app wants to categorize reviews as "positive," "negative," or "neutral" and detect key topics mentioned. Which Comprehend features?**

A. Sentiment Analysis + Key Phrase Extraction  
B. Topic Modeling + Language Detection  
C. Entity Recognition + Relationship Extraction  
D. Text Classification + Classification Endpoint

<details><summary><strong>Answer: A - Sentiment + Key Phrase</strong></summary>

**Why A?** Sentiment for emotion classification, Key Phrase for topic identification.

**Key Points:**
- **Sentiment** = Positive/negative/neutral
- **Key Phrase** = Topic keywords
- **Topic** = General topic detection
- **Entity** = People, places, orgs

**Exam Tip:** Sentiment = Opinion, Key Phrase = Summary of topics
</details>

---

### Question 5: Entity Recognition

**A healthcare app needs to extract drug names, dosages, and medical conditions from patient notes. Which Comprehend endpoint?**

A. detect_entities  
B. detect_sentiment  
C. detect_topics  
D. classify_text

<details><summary><strong>Answer: A - Detect Entities</strong></summary>

**Why A?** Entity Recognition identifies specific entities like drugs, conditions.

**Key Points:**
- **detect_entities** = Custom entities (drugs, conditions)
- **detect_topics** = General topics
- **detect_sentiment** = Positive/negative

**Exam Tip:** For extracting specific domain entities, use Entity Recognition
</details>

---

### Question 6: Language Detection

**A global company receives support tickets in multiple languages and wants to auto-categorize them. Which Comprehend feature?**

A. Language Detection  
B. Keyword Extraction  
C. Document Classification  
D. Sentiment Analysis

<details><summary><strong>Answer: A - Language Detection</strong></summary>

**Why A?** Language Detection identifies text language automatically.

**Key Points:**
- **Detect Language** = Identify source language
- **Classify Text** = Categorize into predefined classes
- **Extract Keywords** = Find important words

**Exam Tip:** For international apps, Language Detection is essential
</details>

---

## Amazon Transcribe Questions

### Question 7: Basic Transcription

**A call center wants to automatically transcribe customer calls. Which Transcribe feature?**

A. transcribe_media  
B. start_transcription_job  
C. create_transcription_job  
D. both B and C

<details><summary><strong>Answer: D - Both B and C</strong></summary>

**Why D?** Both start_transcription_job and create_transcription_job start transcription.

**Key Points:**
- **transcribe_media** = Direct transcription request
- **create_transcription_job** = Create job in console
- **start_transcription_job** = Start existing job

**Exam Tip:** Use create_transcription_job for production
</details>

---

### Question 8: Multi-Speaker

**A conference app wants to differentiate between speakers in meeting recordings. Which Transcribe feature essential?**

A. Speaker Diarization  
B. Vocabulary Customization  
C. Punctuation  
D. Language ID

<details><summary><strong>Answer: A - Speaker Diarization</strong></summary>

**Why A?** Speaker Diarization labels speakers (Speaker 1, Speaker 2, etc.)

**Key Points:**
- **Speaker Diarization** = Label different speakers
- **Vocabulary** = Custom terms
- **Punctuation** = Add punctuation
- **Language ID** = Detect language

**Exam Tip:** For multi-person conversations, Speaker Diarization is key
</details>

---

### Question 9: Domain Adaptation

**A medical app needs to transcribe doctor-patient conversations with medical terminology. Which Transcribe feature?**

A. Vocabulary Customization  
B. Domain Adaptation  
C. Multi-Language Support  
D. Streaming Synthesis

<details><summary><strong>Answer: B - Domain Adaptation</strong></summary>

**Why B?** Domain Adaptation trains on domain-specific speech (medical, legal).

**Key Points:**
- **Domain Adaptation** = Train on specific domain
- **Vocabulary** = Add specific terms
- **Streaming** = Real-time transcription

**Exam Tip:** For medical/financial domains, use Domain Adaptation
</details>

---

## Amazon Textract Questions

### Question 10: Table Extraction

**A finance company needs to extract payment tables from bank statements. Which Textract API?**

A. start_document_analysis  
B. compare\_documents  
C. start\_form_detection  
D. analyze_labels

<details><summary><strong>Answer: A - start_document_analysis</strong></summary>

**Why A?** start_document_analysis with Tables=True extracts table structure.

**Key Points:**
- **document_analysis** = Extract both text and tables
- **form_detection** = Extract form data
- **compare_documents** = Find differences

**Exam Tip:** For table extraction, use Textract with Tables=True
</details>

---

### Question 11: Form Data Extraction

**A healthcare app needs to extract patient info from insurance forms. Which Textract feature?**

A. Form Detection  
B. Key-Value Extraction  
C. Table Structure  
D. ID Document Detection

<details><summary><strong>Answer: A - Form Detection</strong></summary>

**Why A?** Form Detection extracts structured data from forms.

**Key Points:**
- **Form Detection** = Extract form fields
- **Key-Value** = Extract key-value pairs
- **Table** = Extract grid data

**Exam Tip:** For structured forms, use Form Detection
</details>

---

### Question 12: Handwriting

**A customer service app needs to process handwritten notes from forms. Which Textract capability?**

A. Handwriting Recognition  
B. Print Recogniton  
C. Table Detection  
D. Form Detection

<details><summary><strong>Answer: A - Handwriting Recognition</strong></summary>

**Why A?** Textract supports both handwriting and printed text.

**Key Points:**
- **Handwriting** = Process handwritten notes
- **Printed** = Standard text recognition
- **Table** = Grid structures

**Exam Tip:** Textract handles both handwriting and printed text
</details>

---

## Amazon Polly Questions

### Question 13: Voice Output

**A call center wants to automatically welcome callers and guide them through self-service options. Which Polly feature essential?**

A. Neural Voices  
B. Streaming Synthesis  
C. Custom Voices  
D. SSML Support

<details><summary><strong>Answer: B - Streaming Synthesis</strong></summary>

**Why B?** Streaming Synthesis allows real-time voice playback.

**Key Points:**
- **Streaming** = Real-time voice output
- **Neural** = High-quality voices
- **Custom** = Brand-specific voices

**Exam Tip:** For real-time call center, use Streaming Synthesis
</details>

---

### Question 14: International Support

**A global app wants to provide voice output in multiple languages. Which Polly feature most important?**

A. 70+ Language Support  
B. Multi-speaker Support  
C. SSML Customization  
D. Voice Cloning

<details><summary><strong>Answer: A - 70+ Languages</strong></summary>

**Why A?** Polly supports 70+ languages with local accents.

**Key Points:**
- **Multi-language** = 70+ languages
- **Neural** = High-quality voices per language
- **Streaming** = Real-time synthesis

**Exam Tip:** Polly's strength = Multi-language, multi-voice support
</details>

---

### Question 15: SSML Customization

**A company wants to create custom voice output with specific pauses and emphasis. Which Polly feature?**

A. SSML Support  
B. Voice Cloning  
C. Custom Voices  
D. Streaming Synthesis

<details><summary><strong>Answer: A - SSML Support</strong></summary>

**Why A?** SSML allows marking up speech with pauses, emphasis, etc.

**Key Points:**
- **SSML** = Speech Synthesis Markup Language
- **Voice Cloning** = Clone person's voice
- **Neural** = Voice quality

**Exam Tip:** SSML = Fine-control over speech synthesis
</details>

---

## Summary Questions

### Question 16: Complete Solution Design

**A company needs:
- Chatbot for customer service
- Image analysis for product images
- Sentiment analysis on reviews
- Speech-to-text for support calls
- Text-to-speech for voice responses
- Table extraction from invoices

Which AWS services combination?**

A. Bedrock, Rekognition, Comprehend, Transcribe, Polly, Textract  
B. Lex, Rekognition, Comprehend, Transcribe, Polly, Forecast  
C. Bedrock, SageMaker, Comprehend, Transcribe, Polly, Textract  
D. Lex, Comprehend, Polly, Textract, Forecast, GroundTruth

<details><summary><strong>Answer: A - All services needed</strong></summary>

**Correct Choice:** Chatbot=Lex, Images=Rekognition, Sentiment=Comprehend, Speech=Transcribe, TTS=Polly, Tables=Textract

**Key Points:**
- **Chatbot** = Lex
- **Images** = Rekognition
- **Sentiment** = Comprehend
- **Speech** = Transcribe
- **TTS** = Polly
- **Tables** = Textract

**Exam Tip:** Match use case to service directly
</details>

---

### Question 17: Service Matching

**Quick service identification:**

1. Chatbots: ___
2. Image analysis: ___
3. Sentiment analysis: ___
4. Speech-to-text: ___
5. Text-to-speech: ___
6. Document tables: ___
7. Foundation models: ___
8. Time-series forecasting: ___

<details><summary><strong>Answers:** 1.Lex, 2.Rekognition, 3.Comprehend, 4.Transcribe, 5.Polly, 6.Textract, 7.Bedrock, 8.Forecast</strong></summary>

**Complete Answer:**

1. Chatbots → Lex
2. Image analysis → Rekognition
3. Sentiment analysis → Comprehend
4. Speech-to-text → Transcribe
5. Text-to-speech → Polly
6. Document tables → Textract
7. Foundation models → Bedrock
8. Time-series forecasting → AWS Forecast

**Exam Tip:** Memorize these direct mappings
</details>

---

## Quick Reference

### Service Categories

| Service Category | AWS Services |
|-----------------|--------------|
| Foundation Models | Bedrock |
| Computer Vision | Rekognition |
| NLP/Text | Comprehend |
| Speech Recognition | Transcribe |
| Document Analysis | Textract |
| Text-to-Speech | Polly |
| Chatbots | Lex |
| Time-Series | Forecast |
| Data Labeling | Ground Truth |
| ML Platform | SageMaker |

---

*Total Questions: 17*  
*Difficulty Levels: Easy-Medium-Hard*
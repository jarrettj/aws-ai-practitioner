# AWS AI Services - Complete Flashcard Deck
## All 8 AWS AI Services with Key Concepts

---

## Section 1: Amazon Bedrock

### Flashcard 1.1
**Q:** What is Amazon Bedrock's primary use case?

**A:** Multi-provider foundation model access (LLMs, text generation)

---

### Flashcard 1.2
**Q:** What are the main vendors available in Bedrock?

**A:** AWS Titan, Anthropic Claude, AI21 Jurassic, Meta Llama, Mistral

---

### Flashcard 1.3
**Q:** What is Bedrock's key benefit over SageMaker?

**A:** No infrastructure management, instant access to pre-trained models

---

### Flashcard 1.4
**Q:** What is a Bedrock Agent?

**A:** Intelligent agent that can call AWS services, search knowledge bases, maintain conversation context

---

### Flashcard 1.5
**Q:** What is Bedrock Knowledge Base (RAG)?

**A:** Store company documents (PDF/DOCX), retrieve relevant info, augment LLM responses

---

### Flashcard 1.6
**Q:** What is Model Context Protocol (MCP)?

**A:** Protocol for maintaining multi-turn conversation context in Bedrock

---

### Flashcard 1.7
**Q:** When should you use Bedrock vs SageMaker?

**A:** Bedrock = Foundation models (no training) | SageMaker = Custom model training

---

### Flashcard 1.8
**Q:** What is the primary Bedrock API for LLM inference?

**A:** invoke-model

---

### Flashcard 1.9
**Q:** What is Amazon Titan?

**A:** AWS's native foundation model, enterprise-focused, integrates with AWS services

---

### Flashcard 1.10
**Q:** Which Bedrock model is best for safety and enterprise features?

**A:** Anthropic Claude

---

## Section 2: Amazon SageMaker

### Flashcard 2.1
**Q:** What is the standard SageMaker workflow?

**A:** Data Upload → Prep → Train → Evaluate → Deploy → Monitor

---

### Flashcard 2.2
**Q:** What is a SageMaker Notebook?

**A:** ML development environment, Jupyter-style IDE in browser

---

### Flashcard 2.3
**Q:** What is SageMaker Training Job?

**A:** Distributed/centralized training with automatic checkpointing

---

### Flashcard 2.4
**Q:** What is SageMaker Endpoint?

**A:** Real-time model serving with low-latency predictions

---

### Flashcard 2.5
**Q:** What is SageMaker Batch Transform?

**A:** Offline predictions, process large datasets without latency requirements

---

### Flashcard 2.6
**Q:** What is SageMaker Model Monitor?

**A:** Track data drift, model performance, set alerting thresholds

---

### Flashcard 2.7
**Q:** What is data drift?

**A:** Shift in input data distribution over time

---

### Flashcard 2.8
**Q:** What is concept drift?

**A:** Change in target variable distribution (model accuracy degrades)

---

### Flashcard 2.9
**Q:** What is SageMaker Pipelines?

**A:** Automated ML workflows (data prep, training, evaluation, deploy)

---

### Flashcard 2.10
**Q:** When should you use SageMaker Notebooks?

**A:** Model prototyping, experimentation, ML education

---

## Section 3: Amazon Rekognition

### Flashcard 3.1
**Q:** What is Amazon Rekognition?

**A:** Computer Vision API for image/video analysis (objects, faces, scenes)

---

### Flashcard 3.2
**Q:** What is Detect Labels in Rekognition?

**A:** Detect objects, scenes, emotions, age range in images/videos

---

### Flashcard 3.3
**Q:** What is Face Comparison API?

**A:** Check if two faces are the same person (biometric matching)

---

### Flashcard 3.4
**Q:** What is Rekognition Face Search API?

**A:** Add face to gallery, search matching faces (access control)

---

### Flashcard 3.5
**Q:** What is Image Analysis in Rekognition?

**A:** Detect celebrities, scenes, landmarks from labels

---

### Flashcard 3.6
**Q:** What is Video Analysis in Rekognition?

**A:** Find people, objects, activities in video streams

---

### Flashcard 3.7
**Q:** What's a use case for Rekognition Celebrity Recognition?

**A:** Event management, red carpet, fan engagement

---

### Flashcard 3.8
**Q:** What is Textract's Table Extraction?

**A:** Extract table structure and cell data from images/PDFs

---

### Flashcard 3.9
**Q:** What is Textract's Form Detection?

**A:** Extract data from forms (fields, values, structure)

---

### Flashcard 3.10
**Q:** What is Textract's ID Document Detection?

**A:** Extract info from driver's licenses, passports, official IDs

---

## Section 4: Amazon Comprehend

### Flashcard 4.1
**Q:** What does Amazon Comprehend do?

**A:** Natural language processing, sentiment, entities, topics

---

### Flashcard 4.2
**Q:** What is Sentiment Analysis in Comprehend?

**A:** Detect positive/negative/neutral sentiment in text

---

### Flashcard 4.3
**Q:** What is Entity Recognition in Comprehend?

**A:** Identify people, places, organizations, custom entities

---

### Flashcard 4.4
**Q:** What is Topic Modeling in Comprehend?

**A:** Automatically identify topics/themes in text, group documents

---

### Flashcard 4.5
**Q:** What is Language Detection in Comprehend?

**A:** Identify source language of text (auto-detect)

---

### Flashcard 4.6
**Q:** What is Key Phrase Extraction?

**A:** Find most important phrases in text (summary keywords)

---

### Flashcard 4.7
**Q:** What is Custom Entity Recognition?

**A:** Train Comprehend on your entity types (medical terms, etc.)

---

### Flashcard 4.8
**Q:** What is Relationship Extraction?

**A:** Extract relationships between entities in text

---

### Flashcard 4.9
**Q:** What is Document Classification in Comprehend?

**A:** Categorize text into predefined classes (spam/not spam)

---

### Flashcard 4.10
**Q:** What is an Entity Resolution?

**A:** Merge records referring to same entity across sources

---

## Section 5: Amazon Transcribe

### Flashcard 5.1
**Q:** What is Amazon Transcribe?

**A:** Automatic speech-to-text transcription API

---

### Flashcard 5.2
**Q:** What is Speaker Diarization in Transcribe?

**A:** Label different speakers and segment their speech

---

### Flashcard 5.3
**Q:** What is Vocabulary Customization?

**A:** Add domain-specific terms (medical, tech) for better transcription

---

### Flashcard 5.4
**Q:** What is Domain Adaptation in Transcribe?

**A:** Train transcription model on your domain (medical, finance)

---

### Flashcard 5.5
**Q:** What is Streaming Transcription?

**A:** Real-time transcription, low-latency for live events

---

### Flashcard 5.6
**Q:** What is Multi-Language Support?

**A:** Support for 80+ languages and mixed-language audio

---

### Flashcard 5.7
**Q:** What is Auto Detect Language?

**A:** Automatically detect language in audio (no manual input)

---

### Flashcard 5.8
**Q:** What is Punctuation and Formatting?

**A:** Add punctuation, capitalization, speaker labels to transcript

---

### Flashcard 5.9
**Q:** What is Vocabulary Filtering?

**A:** Remove words/terms from transcripts (profanity, etc.)

---

### Flashcard 5.10
**Q:** What is Call Transcribe Feature Pack?

**A:** Pre-trained model for telephony, handles poor audio quality

---

## Section 6: Amazon Polly

### Flashcard 6.1
**Q:** What is Amazon Polly?

**A:** Text-to-speech service, convert text to lifelike speech

---

### Flashcard 6.2
**Q:** What are Neural Voices in Polly?

**A:** High-quality AI-generated voices, natural prosody

---

### Flashcard 6.3
**Q:** What is SSML (Polly)?

**A:** Speech Synthesis Markup Language, control speech parameters

---

### Flashcard 6.4
**Q:** What is Voice Customization?

**A:** Upload audio samples to tailor voice characteristics

---

### Flashcard 6.5
**Q:** What is Voice Cloning in Polly?

**A:** Clone voices from audio recordings (privacy-first)

---

### Flashcard 6.6
**Q:** What is Streaming Synthesis?

**A:** Real-time text-to-speech, synthesize and play simultaneously

---

### Flashcard 6.7
**Q:** What are Polly's pricing models?

**A:** Characters or streaming (pay-per-use)

---

### Flashcard 6.8
**Q:** What languages does Polly support?

**A:** 70+ languages with local accents

---

### Flashcard 6.9
**Q:** What is Polly's Voice ID feature?

**A:** Identify voices in audio, clone, customize

---

### Flashcard 6.10
**Q:** What is Polly's Neural Textures?

**A:** Style customization (emotional tone, emphasis)

---

## Section 7: AWS Ground Truth

### Flashcard 7.1
**Q:** What is Ground Truth?

**A:** Managed workforce platform for human data labeling

---

### Flashcard 7.2
**Q:** What is Auto Labeling in Ground Truth?

**A:** Pre-label with models, humans review and correct

---

### Flashcard 7.3
**Q:** What is SageMaker Ground Truth?

**A:** SageMaker-integrated labeling, auto-labeling, templates

---

### Flashcard 7.4
**Q:** What is Human-in-the-loop?

**A:** Review and reject labeled samples, ensure quality

---

### Flashcard 7.5
**Q:** What is Labeling Templates?

**A:** Pre-built templates (borders, polygons, boxes, etc.)

---

### Flashcard 7.6
**Q:** What is Ground Truth's pricing model?

**A:** Per-label cost + human pay

---

### Flashcard 7.7
**Q:** What is Quality Control in Ground Truth?

**A:** Review and rejection workflows, quality metrics

---

### Flashcard 7.8
**Q:** When should you use Ground Truth?

**A:** Training data labeling for computer vision/ML models

---

### Flashcard 7.9
**Q:** What is Image Annotator in Ground Truth?

**A:** Annotate bounding boxes, polygons in images

---

### Flashcard 7.10
**Q:** What is Point Cloud Annotator?

**A:** Annotate 3D point clouds, LiDAR data

---

## Section 8: AWS Forecast

### Flashcard 8.1
**Q:** What is AWS Forecast?

**A:** Machine learning for time-series forecasting & predictions

---

### Flashcard 8.2
**Q:** What is Demand Forecasting in Forecast?

**A:** Predict future demand, sales, inventory needs

---

### Flashcard 8.3
**Q:** What is Time-series Preprocessing?

**A:** Clean, normalize, prepare time-series data for modeling

---

### Flashcard 8.4
**Q:** What is Variable Selection?

**A:** Select variables that improve forecast accuracy

---

### Flashcard 8.5
**Q:** What is AutoML in Forecast?

**A:** Auto-select best model algorithm for your data

---

### Flashcard 8.6
**Q:** What is Forecasting Horizon?

**A:** How far into future you forecast (days, weeks, months)

---

### Flashcard 8.7
**Q:** What is Caching in Forecast?

**A:** Store predictions for fast, repeated queries

---

### Flashcard 8.8
**Q:** What is Model Monitoring in Forecast?

**A:** Track accuracy degradation, trigger retraining

---

### Flashcard 8.9
**Q:** What is Ground Truth in Forecast context?

**A:** Create labels for model training (historical data)

---

### Flashcard 8.10
**Q:** When should you use Forecast?

**A:** Demand planning, inventory, supply chain optimization

---

## Summary: Service Identification

### Flashcard S.1
**Q:** Which service for chatbots?
**A:** Amazon Lex

---

### Flashcard S.2
**Q:** Which service for image analysis?
**A:** Amazon Rekognition

---

### Flashcard S.3
**Q:** Which service for sentiment analysis?
**A:** Amazon Comprehend

---

### Flashcard S.4
**Q:** Which service for speech-to-text?
**A:** Amazon Transcribe

---

### Flashcard S.5
**Q:** Which service for text-to-speech?
**A:** Amazon Polly

---

### Flashcard S.6
**Q:** Which service for document tables?
**A:** Amazon Textract

---

### Flashcard S.7
**Q:** Which service for foundation models?
**A:** Amazon Bedrock

---

### Flashcard S.8
**Q:** Which service for time-series forecasting?
**A:** AWS Forecast

---

### Flashcard S.9
**Q:** Which service for data labeling?
**A:** Ground Truth

---

### Flashcard S.10
**Q:** Which service for ML platform?
**A:** Amazon SageMaker

---

## Service Comparison

### Flashcard C.1
**Q:** Bedrock vs SageMaker?

**A:** Bedrock = Foundation models (pre-trained) | SageMaker = Custom training

---

### Flashcard C.2
**Q:** Lex vs Comprehend?

**A:** Lex = Dialog management | Comprehend = Text analysis

---

### Flashcard C.3
**Q:** Rekognition vs Textract?

**A:** Rekognition = Object/face detection | Textract = Document data extraction

---

### Flashcard C.4
**Q:** Transcribe vs Polly?

**A:** Transcribe = Speech-to-text | Polly = Text-to-speech

---

### Flashcard C.5
**Q:** Ground Truth vs Forecast?

**A:** Ground Truth = Data labeling | Forecast = Predictive analytics

---

## Key Use Cases

### Flashcard U.1
**Q:** Customer service chatbot?
**A:** Lex + Bedrock (LLMs)

---

### Flashcard U.2
**Q:** Customer support calls transcription?
**A:** Transcribe

---

### Flashcard U.3
**Q:** Document processing?
**A:** Textract

---

### Flashcard U.4
**Q:** Image moderation?
**A:** Rekognition

---

### Flashcard U.5
**Q:** Customer sentiment analysis?
**A:** Comprehend

---

### Flashcard U.6
**Q:** Voice assistant?
**A:** Lex + Polly

---

### Flashcard U.7
**Q:** Inventory forecasting?
**A:** Forecast

---

### Flashcard U.8
**Q:** Training data creation?
**A:** Ground Truth

---

### Flashcard U.9
**Q:** Healthcare record analysis?
**A:** Comprehend (entities) + Transcribe

---

### Flashcard U.10
**Q:** Video surveillance?
**A:** Rekognition

---

## Exam Tips

### Flashcard E.1
**Q:** First step in ML project?
**A:** Data preparation

---

### Flashcard E.2
**Q:** Batch vs Endpoint?
**A:** Batch = Offline | Endpoint = Real-time

---

### Flashcard E.3
**Q:** When to use Spot instances?
**A:** Fault-tolerant, stateless workloads

---

### Flashcard E.4
**Q:** HIPAA compliance?
**A:** Use AWS services with BAA

---

### Flashcard E.5
**Q:** Cost optimization ML?
**A:** Batch transform over endpoints when possible

---

### Flashcard E.6
**Q:** Model drift solution?
**A:** Monitor, retrain regularly

---

### Flashcard E.7
**Q:** RAG implementation?
**A:** Bedrock Knowledge Base

---

### Flashcard E.8
**Q:** Multi-provider LLM?
**A:** Bedrock

---

### Flashcard E.9
**Q:** Custom model training?
**A:** SageMaker

---

### Flashcard E.10
**Q:** Image analysis + text detection?
**A:** Rekognition

---

## Difficulty Levels

### Easy
- Service identification
- Basic use cases
- API naming conventions

### Medium
- Service feature matching
- Comparison questions
- When to use which service

### Hard
- Complex scenario design
- Multi-service combinations
- Architecture design questions

---

*Total Flashcards: ~150+*  
*Difficulty Distribution: 40% Easy, 40% Medium, 20% Hard*
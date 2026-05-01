# AWS AI Practitioner Exam-Style Quiz 📝

---

## Quiz 1: AWS AI Services Fundamentals

### Question 1
**You need to build a customer support bot that can understand natural language queries and respond automatically. Which AWS service is the MOST appropriate choice?**

A. Amazon Comprehend  
B. Amazon Lex  
C. Amazon Polly  
D. Amazon Rekognition

<details><summary><strong>Answer: B - Amazon Lex</strong></summary>

**Explanation:** Amazon Lex is AWS's service for building voice and text chatbots with natural language understanding (NLU). It combines automatic speech recognition (ASR) and natural language understanding.

**Key Points:**
- **Lex** = Chatbots/Voice assistants
- **Comprehend** = Sentiment/Entity analysis  
- **Polly** = Text-to-speech
- **Rekognition** = Image/video analysis

**Common Confusion:** Comprehend (NLP) vs Lex (chatbots)
</details>

**Quiz 001-021**  
**Difficulty:** Easy

---

### Question 2
**A company wants to analyze customer review sentiment in real-time. Which service combination would provide the MOST comprehensive solution?**

A. Amazon Transcribe + Amazon Comprehend  
B. Amazon Rekognition + Amazon Polly  
C. Amazon Textract + Amazon Lex  
D. Amazon SageMaker + AWS Lambda

<details><summary><strong>Answer: A - Amazon Transcribe + Amazon Comprehend</strong></summary>

**Explanation:** 
- **Transcribe** converts audio to text (from customer reviews/podcasts)
- **Comprehend** analyzes sentiment in the transcribed text

**Why not B:** Rekognition (images) + Polly (TTS) doesn't process reviews
**Why not C:** Textract (documents) is not for audio

**Exam Tip:** Always think about: Audio → Transcribe → Text → Comprehend
</details>

**Quiz 002-121**  
**Difficulty:** Medium

---

### Question 3
**You are deploying a machine learning model for real-time predictions. Which SageMaker component provides the MOST appropriate traffic management?**

A. SageMaker Processing  
B. SageMaker Endpoints  
C. SageMaker Notebooks  
D. SageMaker Pipelines

<details><summary><strong>Answer: B - SageMaker Endpoints</strong></summary>

**Explanation:**
- **Endpoints** = Real-time prediction with traffic management, auto-scaling, model routing
- **Processing** = Data preparation jobs
- **Notebooks** = Development environment
- **Pipelines** = Automated ML workflows

**Traffic Management includes:**
- Model routing strategies
- Batch mode
- Auto-scaling
- Inference optimization
</details>

**Quiz 003-121**  
**Difficulty:** Medium

---

### Question 4
**Which Bedrock feature enables you to create intelligent agents that can call AWS services and search knowledge bases?**

A. Amazon Titan  
B. Bedrock Agents  
C. Foundation Model Access  
D. Model Fine-tuning

<details><summary><strong>Answer: B - Bedrock Agents</strong></summary>

**Explanation:** Bedrock Agents enable creation of intelligent agents that can:
- Understand user intents
- Call AWS services (e.g., GetItem from DynamoDB)
- Search knowledge bases (via knowledge base features)
- Maintain context across conversations

**Bedrock Agents vs Models:**
- **Agents** = Orchestrators that use models
- **Models** = Actual LLMs (Titan, Claude, Llama)

**Exam Tip:** Agents = Orchestrator, Models = The brains
</details>

**Quiz 004-121**  
**Difficulty:** Medium

---

### Question 5
**A healthcare company needs to process medical images for diagnosis. Which AWS AI service has built-in capabilities for medical imaging?**

A. Amazon Rekognition  
B. Amazon SageMaker Clarify  
C. Amazon Textract  
D. Amazon Polly

<details><summary><strong>Answer: A - Amazon Rekognition</strong></summary>

**Explanation:** Amazon Rekognition has specialized features including:
- Medical imaging (with medical vocabularies)
- Custom detection models for medical use cases
- HIPAA-eligible (signable BCAs)

**Rekognition Medical Features:**
- Detects anatomical structures
- Medical imaging analysis
- Custom medical models

**Why not others:**
- SageMaker Clarify = Model interpretability, not imaging
- Textract = Document text, not medical images
- Polly = Voice, irrelevant
</details>

**Quiz 005-121**  
**Difficulty:** Medium

---

## Quiz 2: Model Development & Deployment

### Question 6
**Which SageMaker component is specifically designed for feature-store management?**

A. SageMaker Feature Store  
B. SageMaker Data Wrangler  
C. SageMaker Debugger  
D. SageMaker Model Monitor

<details><summary><strong>Answer: A - SageMaker Feature Store</strong></summary>

**Explanation:** SageMaker Feature Store provides:
- Online and offline feature storage
- Feature retrieval for training and serving
- Feature versioning
- Feature lineage

**SageMaker Studio Components:**
- **Feature Store** = Feature management
- **Data Wrangler** = Automated feature engineering
- **Debugger** = Debugging model training
- **Model Monitor** = Drift detection

**Exam Tip:** Feature Store enables offline/online consistency
</details>

**Quiz 006-121**  
**Difficulty:** Easy

---

### Question 7
**You're monitoring a deployed model and notice performance degradation. Which SageMonitor capability detects "concept drift"?**

A. Data drift detection  
B. Concept drift detection  
C. Anomaly detection  
D. Latency monitoring

<details><summary><strong>Answer: B - Concept drift detection</strong></summary>

**Explanation:**
- **Data drift** = Input feature distribution changes
- **Concept drift** = Relationship between input and target changes

**Example:**
- Data drift: Customer age distribution shifts
- Concept drift: What "fraudulent transaction" means changes

**Model Monitor Features:**
- Drift detection (both data and concept)
- Baseline comparison
- Alerting to SNS/Email

**Exam Tip:** Distinguish data drift (input data) vs concept drift (model relevance)
</details>

**Quiz 007-121**  
**Difficulty:** Hard

---

### Question 8
**What is the primary purpose of using spot instances for ML training jobs?**

A. Lower cost for interruptible workloads  
B. Higher availability  
C. Faster inference  
D. Automatic scaling

<details><summary><strong>Answer: A - Lower cost for interruptible workloads</strong></summary>

**Explanation:**
- **Spot instances** = Up to 90% cheaper than on-demand
- **Good for:** Training jobs, batch processing (can restart)
- **Not for:** Production endpoints (stateful), real-time serving

**Cost Savings:**
- Training jobs with spot instances: Up to 60-90% cost reduction
- Can resume from checkpoint if interrupted

**Exam Tip:** Spot = Cheap but interruptible. Use for training. Not for production.
</details>

**Quiz 008-121**  
**Difficulty:** Medium

---

### Question 9
**Which service is MOST appropriate for extracting tables from scanned invoices?**

A. Amazon Rekognition  
B. Amazon Textract  
C. Amazon Comprehend  
D. Amazon Polly

<details><summary><strong>Answer: B - Amazon Textract</strong></summary>

**Explanation:** Amazon Textract specializes in:
- **Table extraction**: Extract grids, rows, columns from documents
- **Form extraction**: Structured data from forms
- **ID documents**: Driver's licenses, passports
- **Handwritten text**: Recognition from images

**Textract Features:**
- Key-value extraction
- Form data extraction
- Table structure extraction
- ID document verification

**Exam Tip:** Textract = Document data extraction. Not images (Rekognition) or text analysis (Comprehend)
</details>

**Quiz 009-121**  
**Difficulty:** Easy

---

### Question 10
**A company wants to implement voice interactions for customers in multiple languages. Which service would be used for speech-to-text conversion?**

A. Amazon Polly  
B. Amazon Transcribe  
C. Amazon Lex  
D. Amazon Rekognition

<details><summary><strong>Answer: B - Amazon Transcribe</strong></summary>

**Explanation:**
- **Transcribe** = Speech-to-text (ASR)
- **Polly** = Text-to-speech
- **Lex** = Chatbots with ASR
- **Rekognition** = Image/video analysis

**Transcribe Features:**
- High accuracy ASR
- Speaker diarization
- Language identification
- Vocabulary customization
- Medical/financial vocabularies

**Exam Tip:** Remember: Transcribe hears, Polly speaks
</details>

**Quiz 010-121**  
**Difficulty:** Easy

---

## Complete Quiz

**Score: ___/10**  
**Date: ___/___/____**

**Review Tips:**
- Focus on areas with incorrect answers
- Re-read concept explanations for weak areas
- Create flashcards for terminology

---

## How to Use This Quiz

1. **Attempt questions without looking at answers**
2. **Mark correct/incorrect** for self-assessment
3. **Review explanations** for any you miss
4. **Track progress** in the progress tracker
5. **Re-quiz** after studying weak areas

**Target:** 80%+ before taking the exam

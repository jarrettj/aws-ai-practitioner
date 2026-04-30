# AWS AI Practitioner Practice Questions

---

## Fundamentals - AWS AI Services

### Question 1
**Which AWS service would you use for natural language text classification?**

A. Amazon Rekognition  
B. Amazon Comprehend  
C. Amazon Lex  
D. Amazon Polly

<details><summary><strong>Answer: B - Amazon Comprehend</strong></summary>

Amazon Comprehend is AWS's natural language processing (NLP) service that can extract insights from text using machine learning. It can classify sentiment, detect language, identify entities, and classify text into predefined categories.

**Key use cases:**
- Email categorization
- Content moderation
- Customer sentiment analysis
- Entity extraction from documents

**Why not the others:**
- **Rekognition** - Image/video analysis
- **Lex** - Voice/text chatbots
- **Polly** - Text-to-speech
</details>

**Difficulty:** Easy  
**Exam Domain:** AI Services

---

### Question 2
**What is the primary use case for Amazon Bedrock?**

A. Training custom classification models from scratch  
B. Accessing foundation models via API  
C. Storing large-scale ML datasets  
D. Deploying image recognition pipelines

<details><summary><strong>Answer: B - Accessing foundation models via API</strong></summary>

Amazon Bedrock is a unified API layer that provides access to foundation models from multiple providers (AWS, Anthropic, AI21, Meta, Mistral) for tasks like text generation, summarization, and question answering.

**Key features:**
- Multi-provider foundation model access
- Built-in security and compliance
- Fine-tuning capabilities
- Integration with Amazon Bedrock agents

**Why not the others:**
- AWS re:Invent 2023 showed Bedrock as a foundation model gateway, not a training platform
- Dataset storage uses S3
- Image recognition uses Rekognition
</details>

**Difficulty:** Easy  
**Exam Domain:** Foundation Models

---

### Question 3
**Which AWS service is used to build, train, and deploy ML models with a streamlined workflow?**

A. Amazon Comprehend  
B. Amazon Rekognition  
C. Amazon SageMaker  
D. Amazon Polly

<details><summary><strong>Answer: C - Amazon SageMaker</strong></summary>

SageMaker is AWS's complete ML platform that provides tools for building, training, deploying, and managing ML models. It supports both managed workflows (like Autopilot and Canvas) and custom code (using Scikit-learn, XGBoost, PyTorch, TensorFlow, etc.).

**Core SageMaker features:**
- Data preparation (notebook instances, datasets)
- Model training (training jobs, managed notebooks)
- Model deployment (endpoints, batch transforms)
- Model management (monitors, explainability, drift detection)

</details>

**Difficulty:** Easy  
**Exam Domain:** ML Workflow

---

### Question 4
**Which AWS AI service is specifically designed for image and video analysis?**

A. Amazon Transcribe  
B. Amazon Rekognition  
C. Amazon Textract  
D. Amazon Lex

<details><summary><strong>Answer: B - Amazon Rekognition</strong></summary>

Rekognition analyzes images and videos for content moderation, face detection, scene analysis, and custom object detection.

**Rekognition capabilities:**
- Face detection, comparison, search
- Content moderation (detecting inappropriate imagery)
- Scene analysis (labeling)
- Custom image classification
- Visual search
- Video analytics

**Why not the others:**
- **Transcribe** - Speech-to-text
- **Textract** - Document data extraction
- **Lex** - Voice/text chatbots
</details>

**Difficulty:** Easy  
**Exam Domain:** Computer Vision

---

### Question 5
**What is Amazon Transcribe primarily used for?**

A. Analyzing sentiment in customer reviews  
B. Converting spoken language to text  
C. Extracting text from scanned documents  
D. Generating synthetic speech

<details><summary><strong>Answer: B - Converting spoken language to text</strong></summary>

Transcribe uses automatic speech recognition (ASR) to convert audio/video to text with high accuracy.

**Transcribe features:**
- Automatic speech recognition
- Speaker diarization (identifying who spoke)
- Language identification
- Custom vocabulary (for domain-specific terms)
- Integration with medical/financial vocabularies

**Difficulty:** Easy  
**Exam Domain:** Text-to-Speech & Audio
</details>

---

## SageMaker Deep Dive

### Question 6
**Which SageMaker component is used to manage ML model endpoints and traffic management?**

A. SageMaker Notebooks  
B. SageMaker Processing Jobs  
C. SageMaker Endpoints  
D. SageMaker Pipelines

<details><summary><strong>Answer: C - SageMaker Endpoints</strong></summary>

SageMaker Endpoints provide real-time model serving with traffic management capabilities like model routing, batch mode, and managed inference.

**Traffic management features:**
- Automatic scaling
- Model routing strategies
- Batch transform endpoints
- Inference optimization
- Cost control tools
</details>

**Difficulty:** Medium  
**Exam Domain:** Model Deployment

---

### Question 7
**What is the purpose of a SageMaker Notebooks instance?**

A. To automatically train models  
B. To provide GPU/TPU instances for ML development  
C. To deploy models to production  
D. To monitor model performance

<details><summary><strong>Answer: B - To provide GPU/TPU instances for ML development</strong></summary>

SageMaker Notebooks are JupyterLab environments with GPU/TPU acceleration for developing and testing ML models.

**Notebooks features:**
- Pre-installed ML libraries (TensorFlow, PyTorch, scikit-learn)
- GPU/TPU instances
- Code execution via `%%capture` and `%%time`
- Visualization and debugging tools

**Difficulty:** Medium  
**Exam Domain:** Development Tools
</details>

---

### Question 8
**Which AWS service helps you monitor model quality and data drift automatically?**

A. SageMaker Clarify  
B. SageMaker Model Monitor  
C. Amazon Athena  
D. Amazon QuickSight

<details><summary><strong>Answer: B - SageMaker Model Monitor</strong></summary>

SageMaker Model Monitor enables automated data quality monitoring for ML datasets and trained models, detecting data drift and concept drift before issues impact users.

**Model Monitor features:**
- Data drift detection
- Concept drift detection
- Alerting to email, SNS, CloudWatch
- Customizable thresholds
- Baseline dataset comparison

**Clarify vs Monitor:**
- **Clarify** = Explaining models (interpretability)
- **Monitor** = Monitoring model quality over time
</details>

**Difficulty:** Medium  
**Exam Domain:** Model Monitoring

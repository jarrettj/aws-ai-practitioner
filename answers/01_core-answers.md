# AWS AI Practitioner - Core Answers

---

## Question 1 Answer: B - Amazon Comprehend

**Explanation:** Amazon Comprehend is AWS's natural language processing (NLP) service that can extract insights from text using machine learning. It can classify sentiment, detect language, identify entities, and classify text into predefined categories.

**Key use cases:**
- Email categorization
- Content modulation
- Customer sentiment analysis
- Entity extraction from documents

**Why not the others:**
- **Rekognition** - Image/video analysis
- **Lex** - Voice/text chatbots
- **Polly** - Text-to-speech

---

## Question 2 Answer: B - Accessing foundation models via API

**Explanation:** Amazon Bedrock is a unified API layer that provides access to foundation models from multiple providers (AWS, Anthropic, AI21, Meta, Mistral) for tasks like text generation, summarization, and question answering.

**Key features:**
- Multi-provider foundation model access
- Built-in security and compliance
- Fine-tuning capabilities
- Integration with Amazon Bedrock agents

**Why not the others:**
- AWS re:Invent 2023 showed Bedrock as a foundation model gateway, not a training platform
- Dataset storage uses S3
- Image recognition uses Rekognition

---

## Question 3 Answer: C - Amazon SageMaker

**Explanation:** SageMaker is AWS's complete ML platform that provides tools for building, training, deploying, and managing ML models. It supports both managed workflows (like Autopilot and Canvas) and custom code (using Scikit-learn, XGBoost, PyTorch, TensorFlow, etc.).

**Core SageMaker features:**
- Data preparation (notebook instances, datasets)
- Model training (training jobs, managed notebooks)
- Model deployment (endpoints, batch transforms)
- Model management (monitors, explainability, drift detection)

---

## Question 4 Answer: B - Amazon Rekognition

**Explanation:** Rekognition analyzes images and videos for content modulation, face detection, scene analysis, and custom object detection.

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

---

## Question 5 Answer: B - Converting spoken language to text

**Explanation:** Transcribe uses automatic speech recognition (ASR) to convert audio/video to text with high accuracy.

**Transcribe features:**
- Automatic speech recognition
- Speaker diarization (identifying who spoke)
- Language identification
- Custom vocabulary (for domain-specific terms)
- Integration with medical/financial vocabularies

---

## Question 6 Answer: C - SageMaker Endpoints

**Explanation:** SageMaker Endpoints provide real-time model serving with traffic management capabilities like model routing, batch mode, and managed inference.

**Traffic management features:**
- Automatic scaling
- Model routing strategies
- Batch transform endpoints
- Inference optimization
- Cost control tools

---

## Question 7 Answer: B - To provide GPU/TPU instances for ML development

**Explanation:** SageMaker Notebooks are JupyterLab environments with GPU/TPU acceleration for developing and testing ML models.

**Notebooks features:**
- Pre-installed ML libraries (TensorFlow, PyTorch, scikit-learn)
- GPU/TPU instances
- Code execution via `%%capture` and `%%time`
- Visualization and debugging tools

---

## Question 8 Answer: B - SageMaker Model Monitor

**Explanation:** SageMaker Model Monitor enables automated data quality monitoring for ML datasets and trained models, detecting data drift and concept drift before issues impact users.

**Model Monitor features:**
- Data drift detection
- Concept drift detection
- Alerting to email, SNS, CloudWatch
- Customizable thresholds
- Baseline dataset comparison

**Clarify vs Monitor:**
- **Clarify** = Explaining models (interpretability)
- **Monitor** = Monitoring model quality over time

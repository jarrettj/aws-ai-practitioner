# AWS AI Practitioner Flashcards 🎴

---

## Quick Review Flashcards

### Terminology Cards

---

**Q: What is Amazon Bedrock?**  
**A:** Unified API for accessing foundation models from AWS, AI21, Anthropic, Meta, and Mistral. Enables text generation, summarization, Q&A via pre-trained models.

**Q: What is SageMaker Autopilot?**  
**A:** Automated ML service that prepares data, trains multiple models, and deploys the best model with zero code.

---

**Q: What is speaker diarization?**  
**A:** Process of identifying and distinguishing different speakers in an audio recording (e.g., "Speaker A said this, Speaker B said that").

**Q: What is concept drift?**  
**A:** When the relationship between input features and target output changes over time (model becomes less relevant even if input data looks similar).

**Q: What is data drift?**  
**A:** When the distribution of input feature values changes (e.g., customer age distribution shifts from median 40 to median 50).

---

**Q: What are the differences between Transcribe and Polly?**  
**A:**  
- **Transcribe**: Speech-to-text (hears audio, outputs text)  
- **Polly**: Text-to-speech (takes text, outputs audio voices)  
Remember: Transcribe hears, Polly speaks!

**Q: What is visual search?**  
**A:** Using an image to find similar images across a database (e.g., upload product photo to find identical items sold online).

**Q: What is sentiment analysis?**  
**A:** NLP technique to determine positive, negative, or neutral sentiment in text (e.g., "I love this product!" → positive).

---

### Service Recognition Cards

---

**Q: Need image/video analysis? Use:**  
**A:** Amazon Rekognition (face detection, scene analysis, content moderation, custom detection)

**Q: Need document data extraction? Use:**  
**A:** Amazon Textract (forms, tables, ID documents, handwritten text)

**Q: Need chatbot with voice/text? Use:**  
**A:** Amazon Lex (combines ASR + NLU for conversational interfaces)

**Q: Need sentiment/entity analysis? Use:**  
**A:** Amazon Comprehend (sentiment, entities, language detection, classification)

**Q: Need foundation model access? Use:**  
**A:** Amazon Bedrock (multi-provider LLM access via API)

**Q: Need to build/train/deploy ML models? Use:**  
**A:** Amazon SageMaker (complete ML platform pipeline)

---

### Architecture Cards

---

**Q: What is SageMaker Endpoint?**  
**A:** Real-time model serving component for inference with traffic management, auto-scaling, and low latency.

**Q: What is SageMaker Batch Transform?**  
**A:** Bulk prediction workflow that processes datasets in S3 (lower cost than endpoints, suitable for offline predictions).

**Q: What is SageMaker Studio?**  
**A:** Integrated development environment providing notebooks, data, and model management in one place.

**Q: What is SageMaker Pipelines?**  
**A:** Automated ML workflows that orchestrate steps from data prep → training → validation → deployment.

---

**Q: What is SageMaker Model Monitor?**  
**A:** Monitors deployed models for data drift and concept drift, sending alerts via SNS, email, or custom endpoints.

**Q: What is SageMaker Clarify?**  
**A:** Provides model interpretability, bias detection, and data quality checks during training.

**Q: What is SageMaker Debugger?**  
**A:** Debugging tool for ML training that captures insights into training processes (performance, data quality, etc.).

---

### Use Case Cards

---

**Q: Which service is best for content moderation?**  
**A:** Amazon Rekognition (detects explicit content, age-inappropriate imagery, brand logos)

**Q: Which service for customer chatbots?**  
**A:** Amazon Lex (natural language understanding + ASR for conversational interfaces)

**Q: Which service for transcription of meetings?**  
**A:** Amazon Transcribe (converts audio to searchable text, speaker diarization)

**Q: Which service for IVR phone trees?**  
**A:** Amazon Polly (generates natural-sounding speech from text for phone systems)

**Q: Which service for invoice processing?**  
**A:** Amazon Textract (extracts key-value pairs from scanned invoices, receipts)

---

### AWS AI Service Combinations

---

**Q: How do you process customer support audio calls end-to-end?**  
**A:** Transcribe (audio→text) + Comprehend (text→sentiment/entities) + Lex (chatbot responses) + Polly (text→speech for voice responses)

**Q: What's the workflow for deploying a trained model?**  
**A:** Training Job → Model Package → Endpoint (real-time) OR Batch Transform (offline) → CloudWatch alerts

**Q: How do you create an intelligent research agent?**  
**A:** Bedrock Agent + Knowledge Base (docs) + Model Context Protocol (MCP) → Multi-turn conversations

---

### Exam Tip Cards

---

**Q: Bedrock vs SageMaker for beginners?**  
**A:** **Bedrock** = Easier to start (managed foundation models, no training needed)  
**SageMaker** = Full control, custom training, MLOps features

**Q: When to use batch vs endpoint?**  
**A:** **Endpoint** = Real-time, low-latency, per-request pricing  
**Batch** = Offline, bulk predictions, per-hour compute (cheaper for large datasets)

**Q: Spot instances: good for what?**  
**A:** Interruptible workloads: Training jobs, batch processing, non-production.  
**NOT FOR:** Production endpoints, stateful apps, real-time serving

---

**Q: Data drift vs concept drift: exam distinction?**  
**A:**  
- **Data drift** = Input distribution changes (what you SEE)  
- **Concept drift** = Model-reality relationship changes (what you PREDICT)  
Example: Data drift = customer age changes. Concept drift = what "fraudulent" means changes.

---

**Q: Which services offer HIPAA eligibility?**  
**A:** Most core services including Rekognition, Comprehend, Transcribe, Textract (need signed BCAs)

**Q: What's the benefit of using Model Monitor?**  
**A:** Automatic drift detection, alerting, performance degradation detection before users are impacted

---

### Formula Cards

---

**Q: SageMaker Endpoint vs Batch Transform cost structure?**  
**A:**  
- **Endpoint**: (Request count × Cost per request) + (Compute cost per hour)  
- **Batch**: Compute hours × Cost per hour  
Batch is cheaper for large-scale offline predictions!

**Q: Cost optimization tip for training?**  
**A:** Use **Spot instances** for training jobs = up to 90% cost savings

**Q: Savings Plans vs RIs for ML?**  
**A:** **Savings Plans** = More flexible (any SageCompute, any duration)  
**RI** = Committed to specific instance type (good for predictable endpoints)

---

## Flashcard Study Tips

### Daily Practice
1. Flip cards without looking
2. If you get it wrong, review the relevant section in concept explanations
3. Create your own cards for tricky concepts

### Before Exam
- Aim for 85%+ accuracy daily
- Re-test weekly on cards you miss
- Focus on service identification (Q: "Use which service? A: ___")

### Quick Review Sessions
- 10-minute sessions: 5 random cards
- 30-minute sessions: Full deck + weak areas
- 60-minute sessions: Complete deck + create new cards

---

**Total Cards: ~60**  
**Difficulty: Easy → Medium → Hard**  
**Recommended Daily Practice: 15-30 minutes**

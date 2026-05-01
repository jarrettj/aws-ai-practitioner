# AWS AI Practitioner - Study Notes 📚

---

## Summary of Key Exam Concepts

### Domain 1: AWS AI Fundamentals (20-25% of exam)

#### AWS AI Services Overview
**Core Services to Know:**

| Service | Primary Use | Key Feature |
|---------|-------------|-------------|
| **Bedrock** | Foundation models | Multi-provider access |
| **Rekognition** | Vision | Faces, scenes, moderation |
| **Comprehend** | NLP | Sentiment, entities |
| **Transcribe** | Audio | Speech-to-text |
| **Polly** | Audio | Text-to-speech |
| **Textract** | Documents | Form/table extraction |
| **Lex** | Chatbots | Conversational interfaces |
| **SageMaker** | ML Platform | End-to-end ML workflow |

**Study Summary:**
- Learn each service's PRIMARY use case
- Know common confusion patterns (see tricky-questions.md)
- Study the comparison tables (cost, capabilities)
- Review compliance (HIPAA, GDPR) for each service

---

### Domain 2: Data Preparation (15-20%)

#### Data Preparation Workflow

1. **Data Ingestion** → S3
2. **Quality Validation** → Completeness, types, duplicates
3. **Cleaning** → Missing values, outliers
4. **Transformation** → Feature engineering, feature scaling
5. **Splitting** → Train/Valid/Test sets
6. **Export** → Readiness for training

#### Services for Data Prep

| Service | Purpose | When to Use |
|---------|---------|-------------|
| **SageMaker Processing** | Data preprocessing jobs | ML-specific preprocessing |
| **Glue** | ETL | General data integration |
| **Athena** | Query S3 | Analysis/inspection |
| **Lake Formation** | Data lakes | Data catalog/permissions |
| **Feature Store** | Feature mgmt | Training/serving consistency |

**Study Tip:**
- For ML data: Use SageMaker Processing
- For general ETL: Use Glue
- For batch queries: Use Athena
- For data catalog: Use Lake Formation
- For feature consistency: Use Feature Store

---

### Domain 3: Model Training & Development (15-20%)

#### Training Workflows

**SageMaker Training Components:**

| Component | Purpose |
|-----------|---------|
| **Notebooks** | Development environment (GPU/TPU) |
| **Training Jobs** | Distributed training |
| **Automatic ML** | Autopilot (zero-code) |
| **Pipelines** | Automated ML workflows |
| **Studio** | UI for data/model management |

**Common Training Patterns:**

1. **Autopilot** → Zero-code training
2. **Custom Training** → Using existing code (PyTorch, TensorFlow, etc.)
3. **Pre-trained Models** → Fine-tune existing models

**GPU Instance Types:**
- ml.g4dn.xlarge → 1x NVIDIA T4
- ml.g5.xlarge → 1x NVIDIA A10G
- ml.p4d.xlarge → 8x NVIDIA A100

**Study Tip:**
- Autopilot = Start with this (easiest)
- Custom Training = Use existing models
- Notebooks = Development/Testing
- Training Jobs = Production training
- Pipelines = Production workflows
- Studio = Everything in one place

---

### Domain 4: Model Deployment (20-25%)

#### Deployment Options

**Real-time (Endpoints):**
```
Request → Endpoint → Low Latency → Response
Cost: Per-request + endpoint compute
Scaling: Auto-scaling
Use Case: Customer queries, recommendations
```

**Batch Transform:**
```
Dataset → Batch Transform → S3 Output
Cost: Compute hours
Scaling: Scheduled
Use Case: Offline predictions, bulk processing
```

**Key Differences:**
| Feature | Endpoint | Batch Transform |
|---------|----------|-----------------|
| Latency | Low (real-time) | High (batch) |
| Cost | Per-request | Per-hour |
| Scalability | Auto-scaling | Scheduled |

**Study Tip:**
- **Real-time** → Endpoint
- **Bulk/Offline** → Batch Transform
- Remember: Batch is cheaper for large datasets

---

#### SageMaker Endpoints

**Traffic Management:**
- Model routing
- Batch endpoints
- Inference optimization
- Auto-scaling

**Study Summary:**
- Endpoints provide:
  - Real-time predictions
  - Auto-scaling
  - Traffic management
  - Cost control via scaling policies

---

### Domain 5: Monitoring & Maintenance (15-20%)

#### Model Monitor

**Monitoring Capabilities:**

1. **Data Drift Detection**
   - Input feature distribution changes
   - Example: Age distribution shifts
   - Action: Retrain with new data

2. **Concept Drift Detection**
   - Model-to-output relationship changes
   - Example: Fraud definition changes
   - Action: Retrain, re-evaluate model

3. **Alerting Mechanisms**
   - SNS notifications
   - Email alerts
   - Custom endpoint/webhook
   - CloudWatch alarms

**Study Summary:**
- **Data drift** = Input distribution changed
- **Concept drift** = Model relevance changed
- **Action:** Always retrain when drift detected
- **Alerting:** Multiple mechanisms available

---

#### SageMaker Clarify

**Clarify Features:**

1. **Model Interpretability**
   - Explain predictions
   - Feature importance
   - SHAP values

2. **Bias Detection**
   - Detect biased predictions
   - Fairness assessment
   - Remediation recommendations

3. **Data Quality**
   - Check feature distributions
   - Identify missing values
   - Validate data types

**Study Tip:**
- **Clarify** = Interpretability and bias
- **Monitor** = Drift and performance
- Don't confuse the two!

---

### Domain 6: Cost Optimization (10-15%)

#### Cost Optimization Strategies

**1. Right-Sizing Resources:**
- Choose appropriate instance types
- Use spot instances for flexible workloads
- Auto-scaling configurations

**2. Spot Instances:**
- Up to 90% cheaper than on-demand
- Good for: Training, batch (interruptible)
- Not for: Production, stateful, real-time

**3. Reserved Instances:**
- For predictable deployments
- 1-year or 3-year commitments
- Up to 75% discount

**4. Savings Plans:**
- More flexible than RIs
- Any instance type
- Up to 66% discount

**Study Summary:**
- **Spot** = Training jobs, batch (cheapest)
- **RI** = Predictable endpoints, 1-3 years
- **Savings Plans** = Flexible, any instance
- **On-Demand** = Default, no commitment
- **Auto-scaling** = Dynamic sizing

**Exam Tip:** Questions about "cost optimization" often have spot instances as an answer (when appropriate).

---

### Domain 7: Foundation Models & Bedrock (15-20%)

#### Amazon Bedrock Overview

**Providers Available:**

| Provider | Model Family | Best For |
|----------|--------------|----------|
| **AWS** | Titan | AWS-native, enterprise |
| **Anthropic** | Claude | Safety, long context |
| **AI21** | Jurassic | Text generation |
| **Meta** | Llama 2/3 | Open-source |
| **Mistral** | Mixtral | Efficiency |

**Bedrock Features:**

1. **Model Access:** Multi-provider via API
2. **Fine-tuning:** Customize for domain
3. **Agents:** Multi-step tasks
4. **Knowledge Bases:** RAG integration

#### Bedrock Agents

**Agent Capabilities:**
- Understand user intents
- Call AWS services
- Search knowledge bases
- Multi-turn conversations

**Study Tip:**
- **Agents** = Orchestrators
- **Models** = The brains
- Use agents for complex multi-step tasks

---

### Domain 8: Advanced Topics

#### RAG (Retrieval-Augmented Generation)

**How it works:**
1. **Ingest** documents into vector DB
2. **Retrieve** relevant chunks
3. **Generate** responses with context

**AWS Services:**
- Bedrock + Kendra + S3 = RAG implementation

**Study Summary:**
- RAG = Better answers with your data
- Reduces hallucinations
- Cost-effective alternative to fine-tuning

---

#### Prompt Engineering

**Best Practices:**

1. **Use few-shot** examples
2. **Set clear constraints**
3. **Be specific** about output format
4. **Iterate** on prompts

**Study Tip:**
- Prompt quality directly impacts model output
- Practice writing effective prompts
- Review model responses for accuracy

---

## Exam-Day Strategy

### Time Allocation
- **Fundamentals:** Spend ~25%
- **Service Identification:** Spend ~30%
- **Architecture:** Spend ~25%
- **Cost & Governance:** Spend ~20%

### Common Exam Patterns

1. **"MOST appropriate"** questions
   - Eliminate obviously wrong
   - Choose best fit for requirements
   - Consider compliance, cost, scalability

2. **Scenario-based questions**
   - Identify the use case
   - Match to the right service
   - Consider trade-offs

3. **"TRUE or FALSE"**
   - Focus on absolutes
   - Watch for "always", "never"
   - Think about edge cases

### Review Checklist

Before exam, ensure you can:

- [ ] Differentiate similar services
- [ ] Identify correct service for scenarios
- [ ] Distinguish drift types
- [ ] Recommend cost optimizations
- [ ] Understand compliance requirements
- [ ] Know deployment options
- [ ] Recall model providers
- [ ] Explain monitoring capabilities
- [ ] Recommend appropriate training methods
- [ ] Understand prompt engineering basics

---

## Study Tips for Success

### Daily Practice (30-45 min)
- 10 min: Review flashcards
- 10 min: Answer practice questions
- 10 min: Read AWS documentation
- 5 min: Create new summary notes

### Weekly Review
- Take full practice quiz
- Review incorrect answers
- Update study notes
- Create additional flashcards

### Before Exam (1 week)
- Focus on weak areas
- Review exam-style quiz
- Study tricky questions
- Quick flashcard review

### During Exam
- Read questions carefully
- Skip and return if stuck
- Mark likely answers
- Review time before ending

---

## Resources to Review

### AWS Documentation
- [AWS AI/ML Services](https://aws.amazon.com/solutions/categories/artificial-intelligence/)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/)
- [Amazon SageMaker](https://aws.amazon.com/sagemaker/)
- [Amazon Rekognition](https://aws.amazon.com/rekognition/)
- [Amazon Comprehend](https://aws.amazon.com/comprehend/)
- [Amazon Textract](https://aws.amazon.com/textract/)
- [Amazon Transcribe](https://aws.amazon.com/transcribe/)
- [Amazon Polly](https://aws.amazon.com/polly/)

### AWS Certification
- [ML Specialty Exam Guide](https://aws.amazon.com/certification/certificate/machine-learning-specialty/)
- [AWS Whitepapers](https://aws.amazon.com/whitepapers/)
- [Exam sample questions](https://explore.skillbuilder.aws/)

### Practice Exams
- [AWS Q&A forums](https://forums.aws.amazon.com/)
- [Exam community reviews](https://www.reddit.com/r/aws/)

---

## Quick Reference Commands

### AWS CLI Quick Commands

**SageMaker:**
```bash
# List endpoints
aws sagemaker describe-model-package --package-name my-package

# List models
aws sagemaker list-endpoints

# List models
aws sagemaker list-models
```

**Bedrock:**
```bash
# List models
aws bedrock list-foundation-models

# Invoke model
aws bedrock invoke-model ...
```

**Rekognition:**
```bash
# Detect labels
aws rekognition detect-labels --image-uri s3://bucket/image.jpg
```

**Comprehend:**
```bash
# Detect sentiment
aws comprehend detect-sentiment --text "I love this!"
```

**Textract:**
```bash
# Analyze document
aws textract analyze-document --binary-image-body file://document.jpg
```

**Transcribe:**
```bash
# Transcribe audio
aws transcribe start-transcription-job \
  --name my-job \
  --language-code en-GB \
  --media {s3://bucket/audio.mp3}
```

---

**Good luck with your exam! 🍀**

Last updated: Today
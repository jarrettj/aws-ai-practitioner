# AWS AI Practitioner - Tricky Questions & Common Pitfalls ⚠️

---

## 🎯 Edge Cases and Common Mistakes

### Pitfall 1: Confusing Similar Services

**Q: What's the difference between Comprehend and Lex?**  
**Common Mistake:** Thinking Comprehend can build chatbots.  
**Correction:**  
- **Comprehend** = Text analysis (sentiment, entities, language)  
- **Lex** = Chatbots/dialog flows (with NLU + ASR)  
**Exam Tip:** "Chatbot" → Lex. "Sentiment" → Comprehend

---

**Q: What's the difference between Rekognition and Textract?**  
**Common Mistake:** Using Rekognition for document extraction.  
**Correction:**  
- **Rekognition** = Images/videos (faces, scenes, objects)  
- **Textract** = Documents/forms/tables/text  
**Exam Tip:** "Document/Invoice" → Textract, not Rekognition

---

**Q: What's the difference between Transcribe and Polly?**  
**Common Mistake:** Swapping which does speech-to-text vs text-to-speech.  
**Correction:**  
- **Transcribe** = ASR (audio → text)  
- **Polly** = TTS (text → audio)  
**Exam Tip:** **Transcribe hears, Polly speaks!** Easy phrase to remember.

---

### Pitfall 2: Endpoint vs Batch Transform Confusion

**Scenario:** "I need to predict churn for 1M customers overnight."  
**Wrong Approach:** Create 1M endpoint calls  
**Right Approach:** SageMaker Batch Transform  
**Why:** Endpoint = per-request cost. Batch = per-hour compute (much cheaper for bulk)

---

**Scenario:** "I need real-time fraud detection on transactions."  
**Wrong Approach:** Batch Transform  
**Right Approach:** SageMaker Endpoint  
**Why:** Low-latency, real-time predictions need endpoints

---

**Exam Trick Question Pattern:**
```
Question: "Need [real-time/offline] predictions"
Key words:
- Real-time → Endpoint
- Overnight/Bulk → Batch Transform
- Fast/Low-latency → Endpoint
- Cost-effective for large datasets → Batch Transform
```

---

### Pitfall 3: Data Drift vs Concept Drift

**Scenario:** "Model accuracy dropped, but is it data drift or concept drift?"

**Data Drift Example:**
- Customer age distribution shifted from 40 to 50
- Input data distribution changed
- Solution: Retrain with new data distribution

**Concept Drift Example:**
- Definition of "fraudulent transaction" changed (new fraud patterns)
- Model is outdated for current conditions
- Solution: Retrain with new labels, re-evaluate model definition

**Exam Tip:**  
Q: "The relationship between inputs and output changed" → **Concept drift**  
Q: "The input data distribution changed" → **Data drift**

---

### Pitfall 4: Spot Instances - What to AVOID

**Wrong Assumption:** "Spot instances are always better due to cost."  
**Exam Trap:** Questions that describe production endpoints or real-time serving.  
**Correction:**
**DON'T use Spot for:**
- Production endpoints (stateful)
- Real-time inference
- Applications that can't tolerate interruptions
- Customer-facing services

**DO use Spot for:**
- Training jobs (can checkpoint/restore)
- Batch processing (can restart)
- Non-critical workloads
- Development/testing environments

---

### Pitfall 5: AWS Account Requirements

**Question:** "Which service requires an AWS account with existing ML experience?"  
**Wrong Answer:** SageMaker (no, anyone can use it)  
**Right Answer:** (None of the core AI services require prior ML experience)

**Exam Tip:** All AWS AI services are designed to be used with zero prior ML experience. Documentation + examples + templates make them accessible.

---

### Pitfall 6: HIPAA Compliance

**Question:** "Is Rekognition HIPAA-eligible?"  
**Common Mistake:** Saying "yes" without BCAs  
**Right Answer:** Yes, signed Business Consistency Agreements (BCAs) required  
**Exam Tip:** Most AWS services are HIPAA-eligible WITH signed BCAs

---

### Pitfall 7: Bedrock Providers

**Question:** "Which provider offers the Claude model family?"  
**Wrong Answer:** AWS (no), Meta (no), Mistral (no)  
**Right Answer:** Anthropic (yes)  

---

**Question:** "Which model family is known for safety and long context?"  
**Answer:** Claude (Anthropic)

---

**Question:** "Which model is open-source and customizable?"  
**Answer:** Llama (Meta)

---

**Question:** "Which model is AWS-native?"  
**Answer:** Titan (AWS's own foundation models)

---

**Common Mistake:** Thinking AWS has all models.  
**Correction:** Bedrock is multi-provider (AWS, Anthropic, AI21, Meta, Mistral).

---

### Pitfall 8: Feature Store Architecture

**Question:** "What's the benefit of SageMaker Feature Store?"  
**Common Mistake:** Saying "it provides GPU instances"  
**Right Answer:** Online/offline feature consistency, feature versioning, faster training iterations

**Exam Tip:** Feature Store enables:
- Same features for training AND serving (no duplication)
- Feature versioning (track feature lineage)
- Faster iteration cycles

---

### Pitfall 9: Foundation Model Fine-tuning

**Scenario:** "I want to use a foundation model but for my specific domain."  
**Options:**
1. Fine-tune on your data  
2. Use few-shot via API  
3. Use RAG (retrieve augmented generation)  

**Best Approach:** Often (2) or (3) first before (1)  
**Why:** Fine-tuning requires data + compute. API or RAG is easier/cheaper to start.

**Exam Tip:** Start with API → RAG → Fine-tune. Don't fine-tune immediately.

---

### Pitfall 10: Model Monitor Alerts

**Question:** "How does Model Monitor alert?"  
**Common Mistake:** "Only via SNS"  
**Right Answer:** SNS, email, custom endpoint, or custom monitoring dashboard

**Exam Tip:** Model Monitor supports multiple alerting mechanisms:
- SNS notifications
- Email
- Custom endpoint/webhook
- CloudWatch alarms
- Integration with Lambda functions

---

### Common Exam Traps to Avoid

#### Time-Based Questions

**"Best practice for cost optimization?"**

**Trap:** Pick the most expensive option because you don't read carefully.  
**Tip:** Always read: "cost optimization", "most cost-effective", "reduce costs"

---

#### Security Questions

**"Which is MOST secure?"**

**Trap:** Pick the one that sounds fancy.  
**Tip:** Security involves both:
- Service-level security (AWS-managed)
- Your configuration (BCAs, IAM policies, network)

---

#### "MOST APPROPRIATE" Questions

**"Which service is most appropriate for X?"**

**Exam Tip:** Look for the service that:
1. Matches the core use case
2. Is purpose-built for X
3. Has necessary compliance (HIPAA, GDPR, etc.)
4. Provides required features (real-time vs batch)

**Example:** "Content moderation for images"  
**NOT Rekognition Custom Label:** Rekognition basic content moderation is cheaper and easier.
→ Only use Custom Label for custom object detection.

---

## Quick Reference Table

| Scenario | Common Mistake | Correct Service |
|----------|----------------|-----------------|
| Chatbot | Comprehend | Lex |
| Document text | Rekognition | Textract |
| Voice → Text | Polly | Transcribe |
| Image → Voice | Rekognition | Polly |
| Real-time prediction | Batch Transform | Endpoint |
| Bulk prediction | Endpoint | Batch Transform |
| Face detection | Textract | Rekognition |
| Sentiment | Polly | Comprehend |
| Chatbot Q&A | SageMaker Autopilot | Lex + Bedrock |

---

## Practice with Tricky Questions

### Self-Test Questions

**1. Q:** "A doctor needs to transcribe medical consultations and detect sensitive topics."  
**Wrong A:** Polly (no, that's voice generation)  
**Right A:** Transcribe (transcription) + Comprehend (content analysis)

---

**2. Q:** "Need to deploy a pre-trained fraud detection model for real-time predictions."  
**Wrong A:** Batch Transform (no, that's offline)  
**Right A:** Endpoint (real-time serving)

---

**3. Q:** "Which Bedrock model is open-source?"  
**Wrong A:** Claude (Anthropic is proprietary), Titan (AWS proprietary)  
**Right A:** Llama (Meta open-source)

---

**4. Q:** "Model accuracy dropped, input features now have different distributions."  
**Wrong A:** Concept drift (no, that's when the model relationship changed)  
**Right A:** Data drift (input distribution changed)

---

### Answer Yourself

**Before the exam, you should be able to answer:**

- [ ] Which service for documents? (Textract)
- [ ] Which service for chatbots? (Lex)
- [ ] Which service for images/video? (Rekognition)
- [ ] Which service for voice processing? (Transcribe/Polly)
- [ ] Which service for sentiment? (Comprehend)
- [ ] Batch vs Endpoint cost differences? (Understand)
- [ ] Data vs Concept drift? (Differentiate)
- [ ] Spot instance appropriate use cases? (Recognize)
- [ ] HIPAA compliance requirements? (Sign BCAs)
- [ ] Bedrock providers? (Multi-provider)

---

## Final Tips

### Before Exam

1. **Review this document** - focus on the mistakes you made
2. **Create your own flashcards** for tricky topics
3. **Practice identifying** the right service for scenarios
4. **Understand cost structures** (endpoint vs batch, spot vs on-demand)
5. **Review compliance** requirements (HIPAA, GDPR, etc.)

### During Exam

1. **Read carefully** - "MOST appropriate" doesn't mean "most features", means "right fit"
2. **Eliminate obvious** wrong answers
3. **Think about compliance** needs (HIPAA, etc.)
4. **Consider cost** implications (batch cheaper for bulk)
5. **Identify drift types** quickly (data vs concept)

### After Exam

If you took the exam, note:
- Which questions felt tricky?
- Which concepts needed more practice?
- Which services did you confuse?

Review weak areas before next attempt (if applicable).

---

**Document Version:** 1.0  
**Last Updated:** Today  
**Recommended Review:** Before each exam attempt
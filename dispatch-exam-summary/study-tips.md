# AWS AI Practitioner Exam Study Tips

This guide provides practical advice to help you pass the AWS AI Practitioner (AI-C01) exam with confidence.

## 1. Understanding Exam Questions

AWS AI Practitioner exam questions come in several formats. Learn to identify them:

**Best Action Questions**: These ask "What would you do?" or "How would you recommend?" Focus on:
- Choose the solution that balances cost, performance, and complexity
- AWS typically prefers managed services over self-hosted solutions
- Security and compliance considerations often trump pure functionality
- Remember: AWS recommends starting with built-in AI services before building custom ML models

**Evaluate Output Questions**: These show code or output and ask you to interpret results. Focus on:
- Understanding the AWS CLI commands and their expected outputs
- Recognizing AWS Q, Bedrock, SageMaker, and SageMaker Studio output formats
- Knowing what different metrics (accuracy, F1-score, precision) mean in context
- Be familiar with console screenshot conventions

**Scenario-Based Questions**: Often the trickiest. Use the "least cost-effective" or "most scalable" keywords to eliminate options quickly.

## 2. Key Focus Areas

**MLOps (25% of exam)**: Master SageMaker Pipelines, Model Registry, MLflow integration, CI/CD for ML, and model deployment strategies. Understand when to use endpoint-type vs real-time inference.

**LLMs (20%)**: Know Amazon Titan, Bedrock models (Claude, Llama, Mistral, Jurassic families), prompt engineering basics, and RAG implementation with Kendra. Understand embeddings and vector stores (SageMaker Vector Search).

**Computer Vision (20%)**: Be confident on Rekognition (image/video analysis), Textract (document OCR), Ground Truth, and personalization. Know the difference between pre-trained vs custom models.

**NLP (15%)**: Understand Comprehend (sentiment analysis, entity extraction), Translate, Polly (speech synthesis), and Transcribe (speech-to-text). Know when to use each service.

**RAG (15%)**: Know Retrieval Augmented Generation architecture, how to optimize retrieval for accuracy, and how to structure knowledge bases for retrieval.

## 3. Common Pitfalls to Avoid

- **Don't Overthink**: AWS always prefers their managed services over alternatives. If an option is "self-host" vs "AWS managed," choose AWS managed for cost/performance unless specified.
- **Don't Memorize Exact CLI Flags**: Understand what each command does. The exam tests concepts, not flag memorization.
- **Avoid "All of the Above" Traps**: Sometimes "all of the above" is not correct—evaluate each option independently.
- **Remember Security First**: In scenario questions, security/compliance options often beat other valid technical choices.
- **Know the Service Names**: Be able to name the specific AWS AI service (e.g., not just "text analysis" but "Amazon Comprehend").
- **Budget Consciousness**: AWS favors cost-effective solutions—this appears frequently in scenario analysis.

## 4. Recommended Study Schedule (4 Weeks)

**Week 1: Foundations**
- Days 1-2: Review all AWS AI services from the AWS documentation
- Days 3-4: Complete hands-on labs for Rekognition, Comprehend, Translate, Polly, Transcribe
- Days 5-7: Take first practice test, review weak areas

**Week 2: Deep Dives**
- Days 1-2: Focus on MLOps and SageMaker concepts
- Days 3-4: Study LLMs, Bedrock, and RAG fundamentals
- Days 5-6: Do computer vision and NLP practice questions
- Day 7: Review all services, create flashcards

**Week 3: Application**
- Days 1-3: Complete the official AWS AI Practitioner practice exam
- Days 4-5: Review practice exam answers, take second practice test
- Days 6-7: Identify remaining knowledge gaps

**Week 4: Final Prep**
- Days 1-3: Light review, focus on weak areas
- Days 4-6: Take third practice test under timed conditions
- Day 7: Rest before exam day

## Final Advice

The AWS AI Practitioner exam tests knowledge of AWS AI services, not theoretical ML. Focus on understanding what each service does, when to use each, and AWS's recommended patterns. With 200-300 practice questions and consistent review of AWS documentation, you'll be well-prepared. Good luck!

# AWS Bedrock Foundation Models - Complete Guide

---

## What is Amazon Bedrock?

Amazon Bedrock is a **fully managed, serverless, pay-as-you-go platform** for building generative AI applications with **foundation models** from multiple providers and AWS.

### Key Characteristics

- **No infrastructure to manage**: No GPUs or clusters
- **Multi-provider access**: AWS, Anthropic, AI21, Meta, Mistral
- **Enterprise-grade security**: VPC, isolation, compliance
- **Easy integration**: API endpoints, SDKs
- **Flexible deployment**: Real-time API, async batch processing

---

## Available Model Providers in Bedrock

### 1. **AWS Foundation Models (Titan)**

**Titan Text Express**
- Best for: Text generation, summarization
- Use cases: Chatbots, document summarization
- Context: 8k tokens
- Cost: $0.50-0.75 per 1M tokens (varies)

**Titan Text Lite**
- Best for: Quick responses
- Lower cost
- 8k context
- Faster inference

**Titan Embeddings V2**
- Best for: Vector embeddings
- Use cases: RAG, similarity search
- Languages: 70+ supported
- Performance: High throughput

**Titan Multimodal**
- Best for: Vision + text tasks
- Image understanding + text response

### 2. **Anthropic (Claude)**

**Claude 3.5 Sonnet**
- Best for: Enterprise applications
- Strengths: Context window (200k), safety, reasoning
- Context: 200k tokens
- Use cases: Complex reasoning tasks, long documents
- Languages: Multiple

**Claude 3.5 Sonatta**
- Best for: General NLP tasks
- Balanced performance
- Good for customer interactions

**Claude 3 Haiku**
- Best for: Quick responses
- Fastest inference
- Cost-effective
- Context: 200k tokens

**Claude 3 Sonnet**
- General purpose
- Good balance of speed/quality
- Context: 200k tokens

### 3. **Meta (Llama Family)**

**Llama 3.1** (via Bedrock)
- Best for: Open-source flexibility
- Fine-tuning
- Custom deployment
- Open weights

**Llama 2/3**
- Various model sizes
- Fine-tuning capabilities
- Cost-effective

### 4. **AI21 Labs**

**Jurassic-2**
- Best for: Enterprise features
- Safety features
- Long context support
- Text generation
- Document classification

### 5. **Mistral**

**Mixtral 8x7B**
- Best for: Efficiency
- MoE (Mixture of Experts)
- Cost-effective inference

### 6. **Cohere** (via Bedrock)

**Cohere Command**
- Best for: Embeddings
- Semantic search
- RAG applications

---

## Common Bedrock Patterns

### Pattern 1: Text Generation
```python
import boto3

bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

response = bedrock.invoke_model(
    modelId='anthropic.claude-v2',
    body='What is the capital of France?',
    accept='application/json',
    contentType='application/json'
)
print(response['body'].read().decode('utf-8'))
```

### Pattern 2: Document Analysis
```python
# Summarize a document from S3
document_url = 's3://bucket/mydoc.pdf'
response = bedrock.invoke_model(...)

# Bedrock analyzes document → Summarization result
```

### Pattern 3: Retrieval Augmented Generation (RAG)
```
User Query → Bedrock Agent
   ↓
Vector Search (via Kendra/Pinecone)
   ↓
Augmented Context → Generate Response
```

---

## Bedrock Agents

Bedrock Agents enable you to build intelligent agents that can:

### Agent Capabilities

1. **Understand Intents**: Recognize user request
2. **Call AWS Services**: Lambda, Comprehend, Rekognition
3. **Search Knowledge**: Document retrieval
4. **Maintain Context**: Multi-turn conversations
5. **Take Actions**: Execute workflows

### Agent Use Cases

**Customer Service Agent:**
```
Customer: "Track my package"
   ↓
Agent: Calls AWS Lambda (tracking API)
   ↓
Agent: Retrieves package info from knowledge base
   ↓
Agent: "Your package is in transit!"
```

### Building Agents

```yaml
Agent Steps:
  1. Receive query via LLM
  2. Determine action needed
  3. Call appropriate AWS service
  4. Retrieve relevant knowledge
  5. Synthesize response
  6. Respond to user
```

---

## Cost Considerations

### Model Pricing
- **Titan Express**: $0.50-0.75 per 1M tokens
- **Claude 3**: Varies by model size
- **Llama**: Varies by version

### Cost Optimization Tips

1. **Right-size models**: Use smaller models for simple tasks
2. **Batch processing**: Process multiple requests together
3. **Spot instances**: Use for training (not inference)
4. **Model caching**: Cache common outputs

---

## Security & Compliance

### Enterprise Features

- **VPC Integration**: Private connectivity
- **Data Encryption**: AES-256 encryption
- **Audit Logging**: CloudTrail integration
- **Compliance**: SOC, HIPAA, GDPR
- **Data Isolation**: Customer-managed keys

---

## Advanced Bedrock Features

### Fine-Tuning

- **Custom models**: Fine-tune for domain
- **Prompt tuning**: Optimize prompts
- **Transfer learning**: Leverage pre-trained models

### Retrieval Augmented Generation

- **Kendra integration**: Enterprise search
- **Vector databases**: Pinecone support
- **Multi-modal retrieval**: Images + text

### Model Evaluation

- **Ground Truth dataset**: Evaluation benchmarks
- **Accuracy metrics**: BLEU, ROUGE, perplexity
- **Bias detection**: Fairness assessment

---

## Comparison with Open-Source

| Feature | Bedrock | Self-hosted |
|---------|---------|-----|
| **Infrastructure** | Managed | You manage |
| **Cost** | Pay-per-use | Upfront + ops |
| **Setup Time** | Minutes | Hours/Days |
| **Scaling** | Automatic | Manual/Scripts |
| **Security** | Enterprise-grade | Varies |

**Choose Bedrock when:**
- Need quick setup
- Want multi-provider access
- Need enterprise security
- Don't want ops overhead

**Choose self-hosted when:**
- Need model control
- Have specialized requirements
- Cost-super large volumes
- Data sovereignty requirements

---

## Study Tips for Bedrock

1. **Understand the abstraction**: Bedrock is a service layer, not a training platform
2. **Know the providers**: Be familiar with each provider's strengths
3. **Recognize use cases**: When to use which model
4. **Cost awareness**: Understand pricing models
5. **Prompt engineering**: Bedrock excels at prompt-driven tasks
6. **Enterprise features**: Security, compliance, governance

---

## Quick Reference

| Model | Best For | Context | Cost |
|-------|---------|---------|------|
| Titan Express | General tasks | 8k | Moderate |
| Claude 3.5 | Complex tasks | 200k | Higher |
| Llama 3.1 | Open-source | 8k-8192 | Varies |
| Jurassic-2 | Enterprise | Varies | Paid |

---

*For more detailed examples, refer to the practice questions in 00_practice-questions.md*

# AWS AI Practitioner - Bedrock & Foundation Models Questions 🧠

---

## Bedrock-Specific Practice Questions

### Question 1

**A company wants to use foundation models for customer service chatbots without managing infrastructure. Which AWS service provides Multi-provider foundation model access via API?**

A. Amazon SageMaker  
B. Amazon Bedrock  
C. Amazon Comprehend  
D. Amazon Lex

<details><summary><strong>Answer: B - Amazon Bedrock</strong></summary>

**Why:** Bedrock is AWS's Foundation Models-as-a-Service (FMAAS) platform that provides access to foundation models (LLMs) from multiple providers (AWS, Anthropic, AI21, Meta, Mistral) without managing infrastructure.

**Study Note:**
- **Bedrock** = Multi-provider foundation model access
- **SageMaker** = Custom model training
- **Lex** = Chatbot dialogs
- **Comprehend** = Text analysis

</details>

**Difficulty:** Easy

---

### Question 2

**Which Amazon Bedrock provider is known for safety features and long context windows?**

A. AWS Titan  
B. AI21 Jurassic  
C. Anthropic Claude  
D. Meta Llama

<details><summary><strong>Answer: C - Anthropic Claude</strong></summary>

**Study Note:** Bedrock model providers:
- **Anthropic Claude** = Safety, long context (up to 200K tokens)
- **Meta Llama** = Open-source customization
- **AWS Titan** = AWS-native, enterprise features
- **AI21 Jurassic** = Text generation
- **Mistral** = Efficiency-focused

</details>

**Difficulty:** Medium

---

### Question 3

**You want to create an intelligent research assistant that can search your company's documents, summarize reports, and answer questions. Which Bedrock feature is MOST appropriate?**

A. Fine-tuning  
B. Knowledge Base RAG  
C. Model context protocol  
D. Both B and C

<details><summary><strong>Answer: D - Both B and C</strong></summary>

**Study Note:**
- **Knowledge Base** = Store company docs (PDF/DOCX), use RAG
- **Model Context Protocol** = MCP, multi-turn conversation context
- **Together** = Research assistant with doc search + summarization

**Exam Tip:** For RAG-based Q&A: Bedrock Agents + Knowledge Base + RAG is the approach.

</details>

**Difficulty:** Hard

---

### Question 4

**What is the primary benefit of using Amazon Bedrock over SageMaker for foundation models?**

A. Custom model training  
B. Managed infrastructure  
C. Lower latency  
D. Built-in GPU

<details><summary><strong>Answer: B - Managed infrastructure</strong></summary>

**Study Note:**
- **Bedrock** = Managed foundation model access (no infrastructure)
- **SageMaker** = Custom model training, full control
- **Benefit:** Bedrock = Start quickly with no ML expertise needed. SageMaker = Full control over training/deployment.

</details>

**Difficulty:** Medium

---

### Question 5

**Which Bedrock feature enables you to fine-tune foundation models for your specific domain use case?**

A. Model inversion  
B. Model fine-tuning  
C. Knowledge base ingestion  
D. Model ensembling

<details><summary><strong>Answer: B - Model fine-tuning</strong></summary>

**Study Note:** Bedrock supports:
- **Inference** (use as-is)
- **Fine-tuning** (customize for domain)
- **Knowledge base** (RAG integration)
- **Agents** (multi-step tasks)

**Exam Tip:** Start with inference → RAG → Fine-tune if needed. Don't fine-tune immediately.

</details>

**Difficulty:** Medium

---

### Question 6

**A company wants to use Amazon Bedrock to implement RAG (Retrieval-Augmented Generation) for customer Q&A. Which components are required?**

A. S3 storage  
B. Knowledge base  
C. Bedrock foundation model  
D. Both B and C

<details><summary><strong>Answer: D - Both B and C</strong></summary>

**Study Note:** RAG implementation:
1. **Knowledge Base** = Document ingestion (from S3)
2. **Foundation Model** = Bedrock model for Q&A
3. **Bedrock Agents** = Orchestration (optional)

**Workflow:**
Document ingestion → Index → Retrieve → Model Q&A → Response

</details>

**Difficulty:** Hard

---

### Question 7

**What is a use case for Bedrock Agents?**

A. Simple Q&A  
B. Multi-step orchestration (call services, search docs)  
C. Fine-tuning custom models  
D. Batch inference

<details><summary><strong>Answer: B - Multi-step orchestration</strong></summary>

**Study Note:**

**Bedrock Agents use cases:**
- **Understanding user intents**
- **Calling AWS services** (e.g., read email, fetch from DynamoDB)
- **Searching knowledge bases**
- **Multi-turn conversations** with context

**NOT for:** Simple Q&A (use model directly) or batch inference.

</details>

**Difficulty:** Medium

---

### Question 8

**Which Bedrock API endpoint is used to invoke a foundation model?**

A. create-agent  
B. invoke-model  
C. list-foundation-models  
D. describe-model

<details><summary><strong>Answer: B - invoke-model</strong></summary>

**Study Note:** Common Bedrock APIs:
- **list-foundation-models** = List available models
- **describe-model** = Get model details
- **invoke-model** = Invoke model for inference
- **create-agent** = Create agent
- **invoke-agents** = Call agent

**Exam Tip:** Remember: invoke-model = inference
</details>

**Difficulty:** Hard (API-level)

---

### Question 9

**What is the cost structure for Bedrock?**

A. Only pay for model inference  
B. Per-request + knowledge base storage  
C. Per-hour compute  
D. Flat monthly fee

<details><summary><strong>Answer: B - Per-request + knowledge base storage</strong></summary>

**Study Note:**

**Bedrock Pricing:**
- **Inference**: Pay per output/compute token
- **Knowledge Base**: Storage fees (S3 storage + indexing)
- **Fine-tuning**: Compute charges
- **Knowledge Base ingestion**: Cost for document processing

**Exam Tip:** No hidden costs. You pay for:
- Token usage (input + output)
- Knowledge base storage
- Ingestion processing
- Fine-tuning (if used)

</details>

**Difficulty:** Medium

---

### Question 10

**Which statement about Bedrock is TRUE?**

A. Models are trained by AWS  
B. Models require your training data  
C. Fine-tuning always required  
D. Only AWS Titan models available

<details><summary><strong>Answer: A - Models are trained by AWS</strong></summary>

**Study Note:** Bedrock Foundation Models:
- **Pre-trained** by AWS/Anthropic/Meta/etc.
- **Fine-tuning optional** (not always required)
- **Multi-provider** (not just Titan)
- **Managed** (no infrastructure to manage)

**Exam Tip:** Bedrock models come pre-trained. You can fine-tune or use as-is.

</details>

**Difficulty:** Easy

---

### Question 11

**You want to use Bedrock for text generation but need HIPAA compliance. What must you do?**

A. AWS sign BCAs with you  
B. Bedrock is HIPAA-eligible with signed BCAs  
C. Use SageMaker instead  
D. No AI services support HIPAA

<details><summary><strong>Answer: B - Bedrock is HIPAA-eligible with signed BCAs</strong></summary>

**Study Note:**

**AWS HIPAA Compliance:**
- **Most core services** are HIPAA-eligible WITH signed Business Consistency Agreements (BCAs)
- **Includes:** Bedrock, SageMaker, Transcribe, Comprehend, etc.
- **Not automatic** — BCAs required

**Exam Tip:** Remember: HIPAA eligibility requires signed BCAs for most services.

</details>

**Difficulty:** Medium

---

### Question 12

**What is the difference between Bedrock and Bedrock Agents?**

A. Agents are older  
B. Models vs orchestrators  
C. Agents are free  
D. Models can't handle multi-step

<details><summary><strong>Answer: B - Models vs orchestrators</strong></summary>

**Study Note:**
- **Models** = Actual LLMs (perform inference)
- **Agents** = Orchestrators that use models to:
  - Understand user intents
  - Call AWS services
  - Search knowledge bases
  - Maintain conversation context

**Exam Tip:** Think: Agents = Brain + Limbs, Models = Brain
</details>

**Difficulty:** Hard

---

### Question 13

**Which Bedrock feature enables you to integrate with external tools (e.g., Slack, email)?**

A. Knowledge base  
B. Model Context Protocol (MCP)  
C. Fine-tuning  
D. Knowledge base

<details><summary><strong>Answer: B - Model Context Protocol (MCP)</strong></summary>

**Study Note:**
- **MCP** = Protocol for agents to use external tools
- **Example:** Slack notifications, CRM updates
- **Use case:** Customer service agents that can send emails via external APIs

**Exam Tip:** MCP = Tool integration
</details>

**Difficulty:** Hard

---

### Question 14

**A company wants to quickly test multiple foundation models without committing to one vendor. Which Bedrock feature supports this?**

A. Pre-trained models from multiple providers  
B. Easy model switching via API  
C. Cost comparison tool  
D. All of the above

<details><summary><strong>Answer: D - All of the above</strong></summary>

**Study Note:**
- **Multi-provider models** = AWS Titan, Anthropic Claude, Meta Llama, etc.
- **Easy switching** = API-based model selection
- **Cost comparison** = Choose based on use case
- **Evaluation** = Test models before committing

**Exam Tip:** Bedrock is multi-provider, making model comparison easy.
</details>

**Difficulty:** Medium

---

### Question 15

**What is Amazon Bedrock's Model Context Protocol used for?**

A. Knowledge base indexing  
B. Multi-turn conversation management  
C. Document extraction  
D. Model fine-tuning

<details><summary><strong>Answer: B - Multi-turn conversation management</strong></summary>

**Study Note:**
- **MCP** = Maintains conversation context
- **Multi-turn** = Remember earlier messages
- **Tools** = Enable external tool usage
- **State** = Track conversation history

**Exam Tip:** MCP = Context management for multi-turn conversations
</details>

**Difficulty:** Hard

---

### Question 16

**You're building a customer service agent. The agent needs to:**

1. Answer questions from knowledge base
2. Search customer data (CRM)
3. Send follow-up emails

Which Bedrock feature combination?**

A. Knowledge base + RAG  
B. Bedrock Agents (MCP)  
C. Fine-tuned model  
D. Both B and C

<details><summary><strong>Answer: B - Bedrock Agents (MCP)</strong></summary>

**Study Note:**
**Bedrock Agents:**
- **Knowledge base** = Q&A from docs
- **Tool integration** = CRM search + email sending
- **Agents** = Orchestrates multi-step tasks

**Exam Tip:** For multi-step tasks with tools: Use Bedrock Agents.
</details>

**Difficulty:** Hard

---

### Question 17

**What is the maximum context window of Claude (Anthropic) on Bedrock?**

A. 200K tokens  
B. 40K tokens  
C. 1M tokens  
D. 8K tokens

<details><summary><strong>Answer: A - 200K tokens</strong></summary>

**Study Note:** Bedrock model context:
- **Claude** = Up to 200K tokens
- **Llama** = Typically 8K-16K tokens
- **Titan** = Typically 32K tokens
- **Jurassic** = Varies

**Exam Tip:** Claude has the longest context for Bedrock.

</details>

**Difficulty:** Medium

---

## Summary: Bedrock Key Concepts

### Memory Aids

**"B-E-D-R-O-C-K" Mnemonic:**

**B** = Bedrock = Managed foundation models

**E** = Easy start (no ML expertise needed)

**D** = Multi-provider (AWS, Anthropic, Meta, etc.)

**R** = Retrieval (Knowledge Base RAG)

**O** = Orchestrator (Agents)

**C** = Custom (fine-tuning)

**K** = Knowledge (knowledge bases)

---

### Study Summary

**Core Bedrock Features:**

1. **Inference:** Use pre-trained models
2. **Knowledge Base:** Document search + RAG
3. **Fine-tuning:** Customize for domain
4. **Agents:** Multi-step orchestration
5. **MCP:** Tool integration

**When to use each:**

| Use Case | Bedrock Feature |
|----------|-------------|
| Simple Q&A | Model inference |
| Doc search | Knowledge Base RAG |
| Complex tasks | Agents + MCP |
| Custom domain | Fine-tuning |
| Multi-turn chat | Model context |

---

**Recommended Practice:** 15 questions on Bedrock before exam  
**Target:** Don't miss more than 3

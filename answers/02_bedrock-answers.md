# AWS AI Practitioner - Bedrock Answers

---

## Q31 Answer: B - Amazon Bedrock

**Explanation:** Bedrock is a serverless platform for foundation models via API. It provides access to models from multiple providers without needing to manage the underlying infrastructure.

**Key concept:** Bedrock handles model hosting, scaling, and maintenance automatically through API calls.

**Why not others:**
- **SageMaker** - You manage the infrastructure yourself
- **Comprehend** - Text classification service
- **Lex** - Chatbot/virtual assistant building

---

## Q32 Answer: C - Serverless, managed infrastructure

**Explanation:** Bedrock handles all operations like scaling, patching, and model updates. Self-hosting requires GPU management, infrastructure provisioning, and ongoing maintenance.

**Key benefits:**
- No infrastructure management
- Automatic scaling
- Built-in security and compliance
- Cost optimization through shared resources

**Why not others:**
- You don't own weights in Bedrock
- Costs depend on usage, not lower than self-hosting
- Training from scratch is still possible via SageMaker

---

## Q33 Answer: B - Claude 3 Haiku

**Explanation:** Claude models have up to 200k token context windows, making them ideal for long documents, legal papers, and lengthy reports.

**Context window comparison:**
- **Claude 3 Haiku/Sonnet** - 200k tokens (200 pages)
- **Titan** - Smaller windows
- **Llama** - Varies by version

---

## Q34 Answer: B - Build intelligent agents that call AWS services

**Explanation:** Bedrock Agents enable you to build AI agents that can call other AWS services like Lambda, search Kendra, use DynamoDB, and more to perform complex tasks.

**Key features:**
- Define capabilities (actions)
- Build workflows with steps
- Integration with AWS services
- Multi-step operations

**Why not others:**
- Training custom models happens in SageMaker
- Embeddings are stored in Kendra/DynamoDB
- Image processing is Rekognition

---

## Q35 Answer: C - Meta Llama

**Explanation:** Meta Llama is an open-source foundation model from Meta (Facebook), available via Amazon Bedrock alongside other provider models.

**Available providers in Bedrock:**
- **AWS** - Titan models
- **Anthropic** - Claude models
- **AI21** - Jurix models  
- **Meta** - Llama models
- **Mistral** - Mixtral models

**Why not others:**
- Titan = AWS proprietary
- Claude = Anthropic
- Jurassic = AI21

---

## Q36 Answer: C - Creating vector embeddings for RAG

**Explanation:** Titan Embeddings V2 creates vector representations of text that enable semantic search, powering RAG (Retrieval Augmented Generation) applications.

**Use cases:**
- Semantic search
- Document similarity
- Question answering
- Content recommendation

**Why not others:**
- Text generation = Base models
- Visual search = Rekognition/Image
- Speech = Transcribe

---

## Q37 Answer: B - Bedrock Endpoints

**Explanation:** Bedrock manages endpoints for inference traffic, allowing you to scale requests automatically and optimize costs.

**Endpoint features:**
- Automatic scaling
- Traffic management
- Concurrency control
- Cost optimization

**Why not others:**
- Processing = Data transformation
- Monitor = Quality monitoring
- Lex = Chatbot building

---

## Q38 Answer: B - Batch requests

**Explanation:** Batching multiple requests together reduces the per-request cost and improves efficiency.

**Cost optimization strategies:**
- **Batching** - Combine requests
- **Select right model** - Use less powerful models when possible
- **Monitor usage** - Track and optimize
- **Use reserved capacity** - Commit to certain usage levels

**Why not others:**
- Larger models = More expensive
- Encryption is essential
- Monitoring is mandatory

---

## Q39 Answer: A - VPC Configuration

**Explanation:** VPC Configuration keeps data isolated for multi-tenant applications, ensuring security and compliance with data residency requirements.

**Data isolation features:**
- Dedicated VPCs
- Private subnets
- Security groups
- Network ACLs

**Why not others:**
- Shared endpoints = Shared data
- Public access = Security risk
- Lambda = Compute service

---

## Q40 Answer: B - Model comparison without changing infrastructure

**Explanation:** Bedrock's multi-provider support allows you to compare models from different providers side-by-side to find the best fit for your use case, without migrating infrastructure or code.

**Key benefits:**
- Try different models
- Compare performance
- Change providers as needed
- No code refactoring

**Why not others:**
- Costs vary by model
- Training speed different
- Image quality different

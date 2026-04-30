# AWS AI Practitioner - Comprehensive Question Bank

---

## Question Set 31-40: Bedrock & Model Deployment

### Q31: Which service would you use to access foundation models without managing infrastructure?

A. Amazon SageMaker  
B. Amazon Bedrock  
C. Amazon Comprehend  
D. Amazon Lex

**Answer: B - Amazon Bedrock**

*Key concept: Bedrock is a serverless platform for foundation models via API*

---

### Q32: What is the primary advantage of Amazon Bedrock over self-hosting models?

A. You own the model weights  
B. Lower compute costs  
C. Serverless, managed infrastructure  
D. You can train from scratch

**Answer: C - Serverless, managed infrastructure**

*Why: Bedrock handles all ops, while self-hosting requires GPU management*

---

### Q33: Which model is best suited for processing documents with long contexts?

A. Titan Embeddings  
B. Claude 3 Haiku  
C. Llama 2  
D. Titan Lite

**Answer: B - Claude 3 Haiku**

*Key: Claude models have 200k token context windows for long documents*

---

### Q34: What is the purpose of Bedrock Agents?

A. Train custom models  
B. Build intelligent agents that call AWS services  
C. Store embeddings  
D. Process images

**Answer: B - Build intelligent agents that call AWS services**

*Key: Agents can call Lambda, search docs, use Kendra*

---

### Q35: Which provider offers open-source foundation models?

A. AWS Titan  
B. Anthropic Claude  
C. Meta Llama  
D. AI21 Jurassic

**Answer: C - Meta Llama**

*Key: Llama is open-source from Meta, available via Bedrock*

---

### Q36: What is a key use case for Titan Embeddings V2?

A. Text generation  
B. Visual search  
C. Creating vector embeddings for RAG  
D. Speech recognition

**Answer: C - Creating vector embeddings for RAG**

*Key: Embeddings enable semantic search for RAG applications*

---

### Q37: Which Bedrock service manages your endpoint traffic?

A. SageMaker Processing  
B. Bedrock Endpoints  
C. Comprehend Monitor  
D. Lex Vendors

**Answer: B - Bedrock Endpoints**

*Note: Bedrock manages endpoints for inference traffic*

---

### Q38: What is the best way to optimize costs for Bedrock inference?

A. Use largest models  
B. Batch requests  
C. Disable encryption  
D. Run without monitoring

**Answer: B - Batch requests**

*Why: Batching reduces per-request costs*

---

### Q39: Which feature provides data isolation for multi-tenant applications?

A. VPC Configuration  
B. Shared endpoints  
C. Public access  
D. Lambda integration

**Answer: A - VPC Configuration**

*Key: VPC isolation keeps data separate*

---

### Q40: What is the primary benefit of Bedrock's multi-provider support?

A. Lower costs  
B. Model comparison without changing infrastructure  
C. Faster training  
D. Better images

**Answer: B - Model comparison without changing infrastructure**

*Key: Try multiple models, pick best, no migration needed*

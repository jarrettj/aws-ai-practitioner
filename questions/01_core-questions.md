# AWS AI Practitioner - Core Questions

**Navigation:** See [`../NAVIGATION_GUIDE.md`](../NAVIGATION_GUIDE.md) for full interconnections.

---

## Fundamentals - AWS AI Services

### Question 1
**Which AWS service would you use for natural language text classification?**

A. Amazon Rekognition ([Rekognition Questions](../questions/03_rekognition-questions.md))  
B. Amazon Comprehend ([Comprehend Questions](../questions/04_comprehend-questions.md))  
C. Amazon Lex ([Lex Questions](../aws-pra/02_lex-questions.md))  
D. Amazon Polly ([Polly Questions](../questions/07_polly-questions.md))

**Difficulty:** Easy  
**Exam Domain:** AI Services
**_**[↗ Next → Question 2](#question-2)**_**

---

> **Tip:** For full service descriptions, see [`../aws-pra/README.md`](../aws-pra/README.md)

---

### Question 2
**What is the primary use case for Amazon Bedrock?**

A. Training custom classification models from scratch  
B. Accessing foundation models via API ([Bedrock Questions](../questions/02_bedrock-questions.md))  
C. Storing large-scale ML datasets  
D. Deploying image recognition pipelines ([Rekognition Questions](../questions/03_rekognition-questions.md))

**Difficulty:** Easy  
**Exam Domain:** Foundation Models

---

### Question 3
**Which AWS service is used to build, train, and deploy ML models with a streamlined workflow?**

A. Amazon Comprehend  
B. Amazon Rekognition  
C. Amazon SageMaker  
D. Amazon Polly ([Polly Questions](../questions/07_polly-questions.md))

**Difficulty:** Easy  
**Exam Domain:** ML Workflow

> **See also:** [`../aws-pra/03_sagemaker-deploy.md`](../aws-pra/03_sagemaker-deploy.md) for deployment details.

---

### Question 4
**Which AWS AI service is specifically designed for image and video analysis?**

A. Amazon Transcribe ([Transcribe Questions](../questions/05_transcribe-questions.md))  
B. Amazon Rekognition ([Rekognition Questions](../questions/03_rekognition-questions.md))  
C. Amazon Textract ([Textract Questions](../questions/06_textract-questions.md))  
D. Amazon Lex

**Difficulty:** Easy  
**Exam Domain:** Computer Vision

---

### Question 5
**What is Amazon Transcribe primarily used for?**

A. Analyzing sentiment in customer reviews  
B. Converting spoken language to text ([Transcribe Questions](../questions/05_transcribe-questions.md))  
C. Extracting text from scanned documents ([Textract Questions](../questions/06_textract-questions.md))  
D. Generating synthetic speech ([Polly Questions](../questions/07_polly-questions.md))

**Difficulty:** Easy

> **Related:** Comprehend ([Comprehend Questions](../questions/04_comprehend-questions.md)) for analyzing the resulting text.

---

### Question 6
**A customer needs to automatically extract handwritten text from forms. Which service should they use?**

A. Amazon Polly  
B. Amazon Textract ([Textract Questions](../questions/06_textract-questions.md))  
C. Amazon Lex  
D. Amazon Comprehend

**Difficulty:** Medium

---

### Question 7
**Which AWS service converts text into lifelike, ultra-realistic speech?**

A. Amazon Lex  
B. Amazon Polly ([Polly Questions](../questions/07_polly-questions.md))  
C. Amazon Transcribe  
D. Amazon Textract

**Difficulty:** Easy

---

### Question 8
**AWS Lambda is triggered when a new image is uploaded to S3. Which service can process the image to detect objects?**

A. Amazon Comprehend  
B. Amazon Lex  
C. Amazon Rekognition ([Rekognition Questions](../questions/03_rekognition-questions.md))  
D. Amazon Polly

**Difficulty:** Medium

---

## Study Notes

### **Service Integration Examples**

**Audio Processing Pipeline:**
```
Microphone → Transcribe → Comprehend → Lex → Polly → Speaker
```

**Document Processing Pipeline:**
```
PDF → Textract → Comprehend → Bedrock LLM → Output
```

**Customer Support Pipeline:**
```
Chatbot (Lex) → Comprehend (intent detection) → Bedrock (LLM answers) → Polly (voice output)
```

---

### **Key Takeaways**

| Service | Primary Use |
|---------|-------------|
| **Comprehend** | NLP, sentiment, entities |
| **Rekognition** | Computer vision, images |
| **Transcribe** | Speech-to-text |
| **Polly** | Text-to-speech |
| **Textract** | Document text extraction |
| **Lex** | Chatbot/virtual assistants |
| **Bedrock** | Access to foundation models |
| **SageMaker** | ML model lifecycle |

---

### **Navigation Tips**

- Click any link to jump to related services
- Use `../queries/` for specific service questions
- Use `../aws-pra/` for advanced deployment topics

---

*Last updated: May 2, 2026*

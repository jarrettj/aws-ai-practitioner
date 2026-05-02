# AWS AI Practitioner - Comprehend Answers

---

## Q51: A - detect_sentiment
**Explanation:** detect_sentiment analyzes text for positive/negative sentiment. Returns "POSITIVE", "NEGATIVE", or "NEUTRAL".

**Why not others:**
- detect_entities = Entity recognition
- detect_topics = Topic modeling
- classify_text = Document classification

---

## Q52: A - detect_entities
**Explanation:** detect_entities extracts people, locations, organizations, and custom entities from text.

**Healthcare use case:** Extract drugs, dosages, conditions from medical notes.

**Entity types:**
- People
- Locations
- Organizations
- Entities (custom)
- Relationships

---

## Q53: A - Language Detection
**Explanation:** detect_language identifies the language of input text (English, French, German, Spanish, etc.). Returns language code.

**Use case:** Auto-categorize support tickets by language first.

---

## Q54: A - Key Phrase Extraction
**Explanation:** Extracts the most important phrases from text that summarize what the document is about. Returns top key phrases.

**Use case:** Summarize articles, categorize content by key topics.

---

## Q55: A - Topic Modeling
**Explanation:** Topic Modeling uses ML to automatically detect topics in text. Assigns topics with confidence scores.

**Example:** Articles → Topics: ["sports", "political", "technology"] with confidence scores.

---

## Q56: A - Custom Entity Detection
**Explanation:** Learn a custom entity type (like specific stock tickers, medical terms) using training documents.

**Process:**
1. Prepare training documents
2. Call create_entity_recognition_detector
3. Train the model
4. Use for detection

---

## Q57: A - Relationship Extraction
**Explanation:** Entity Relationships identifies relationships between entities (e.g., "X is the parent of Y").

**Use case:** Genealogy apps, family trees, knowledge graphs.

**Complexity:** Hard - less commonly asked.

---

## Q58: A - Document Classification
**Explanation:** Document Classification categorizes entire documents into predefined categories (contracts, NDAs, memos).

**Setup:** Define document types → Create classifier → Train → Classify documents.

---

## Q59: A - Language Detection + Entity Recognition
**Explanation:** Language Detection identifies text language, then Entity Recognition extracts relevant entities based on that language.

**Multi-language workflow:**
1. Detect language
2. Extract entities
3. Apply language-specific rules

---

## Q60: A - Text Classification
**Explanation:** Text Classification routes texts into predefined categories (billing, tech support, general).

**Similar to:** Document Classification but operates on text rather than full documents.

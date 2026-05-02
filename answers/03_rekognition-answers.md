# AWS AI Practitioner - Rekognition Answers

---

## Q41: B - Face Comparison
**Explanation:** Face Comparison API checks if a face in an image matches a known person's face. This is essential for security authentication.

**Use case:** Security systems verifying authorized personnel.

---

## Q42: A - Detect Labels
**Explanation:** Detect Labels identifies objects, people, emotions in images. Good for retail analytics counting people and analyzing emotions.

**Note:** "Detect Labels" includes "Count API" for object/face counting.

---

## Q43: A - Text Detection (OCR)
**Explanation:** Text Detection (OCR) extracts readable text from images, including on documents, ID cards, and more.

**Why not others:**
- Handwriting Analysis = Not a Rekognition feature
- Form Detection = Textract specialty
- ID Document Detection = Specific Textract feature

---

## Q44: A - Content Moderation
**Explanation:** Content Moderation detects inappropriate images (nudity, violence, weapons) for filtering content.

**Key features:**
- Detect explicit content
- Filter violence
- Detect weapons
- Custom moderation profiles

---

## Q45: A - Medical Imaging Analysis
**Explanation:** Rekognition supports medical use cases with healthcare-compliant versions for analyzing medical images.

**Compliance:** HIPAA-eligible for healthcare applications.

---

## Q46: A - Vehicle Recognition
**Explanation:** Vehicle Recognition detects and counts vehicles, identifies types (car, truck, bus), and tracks vehicle movement.

**Use cases:** Parking lots, traffic monitoring, fleet management.

---

## Q47: A - Custom Label Detection
**Explanation:** Custom Label Detection trains Rekognition to identify your proprietary objects (specific products, items) not in default label set.

**Training:** Upload training images to teach Rekognition your domain.

---

## Q48: A - Face Search
**Explanation:** Face Search finds faces in images from a photo index (library of known faces). Useful for finding celebrities or tracking people.

**Process:**
1. Create index (database of faces)
2. Add faces to index
3. Search images against index

---

## Q49: A - Age and Gender
**Explanation:** Facial Analysis extracts attributes like estimated age range, gender, emotions from detected faces.

**Use case:** Event admission control, demographic analytics.

---

## Q50: A - Image Quality Assessment
**Explanation:** Image Quality Assessment helps filter out poor quality images. While not a direct API, quality metadata is available in analysis results.

**Practical use:** Determine if image needs processing or filtering.

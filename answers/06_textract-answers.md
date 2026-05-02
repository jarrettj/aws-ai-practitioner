# AWS AI Practitioner - Textract Answers

---

## Q71: A - start_document_analysis
**Explanation:** start_document_analysis with table parameters extracts table structure and content from documents.

**Block types returned:**
- BLOCK_LINE
- BLOCK_WORD
- BLOCK_TABLE
- BLOCK_TABLE_CELL

---

## Q72: A - Form Detection
**Explanation:** Form Detection automatically detects form fields like name, address, phone number. Identifies form structure automatically.

**Use case:** Intake forms, application forms, insurance claims.

---

## Q73: A - Handwriting Recognition
**Explanation:** Textract can process both handwritten and printed text. Handwriting recognition is a specialized capability.

**Note:** Less accurate than print recognition but improving.

---

## Q74: A - Key-Value Extraction
**Explanation:** Key-Value Extraction finds keys (e.g., "Invoice Number:") and values (e.g., "INV-123") in documents.

**Use case:** Invoice processing, form data extraction.

---

## Q75: A - ID Document Detection
**Explanation:** ID Document Detection specifically handles driver's licenses, passports, and extracts biographical data.

**Compliance:** Supports KYC (Know Your Customer) processes.

---

## Q76: A - Document Layout Analysis
**Explanation:** Document Layout Analysis understands the visual structure of documents, detecting sections, headers, footers.

**Use case:** Complex contracts, multi-section documents.

---

## Q77: A - compare_documents
**Explanation:** compare_documents returns differences between two similar documents (insertions, deletions, modifications).

**Use case:** Contract reviews, version control for documents.

---

## Q78: A - MICR Check Reading
**Explanation:** MICR (Magnetic Ink Character Recognition) reads numbers printed with special ink at bottom of checks.

**Use case:** Banking, check processing.

---

## Q79: A - Multi-format Support
**Explanation:** Textract supports PDF, images, Office documents, scanned documents.

**Formats:** PDF, JPEG, PNG, TIFF, JPG, and Office files.

---

## Q80: A - Document Layout Analysis
**Explanation:** Document Layout Analysis identifies form fields by their position in the document structure.

**How it works:**
- Detects form areas
- Identifies field boundaries
- Maps fields to locations

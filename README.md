# 🧾 Invoice Extractor (n8n Workflow)

An **AI-powered automation workflow** built with **n8n**, designed to automatically extract, process, and log invoice data from email attachments.  
This workflow integrates **Gmail**, **Google Drive**, **OpenAI**, and **Notion** to fully automate the end-to-end process — from receiving an email to structured data storage.

---

## 🚀 Overview

The **Invoice Extractor** workflow automates the collection and processing of invoice PDFs received via Gmail.  
It:

1. Detects new emails in Gmail with PDF attachments.  
2. Uploads these attachments to Google Drive for storage.  
3. Extracts and parses invoice details using an AI model (OpenAI GPT-4).  
4. Structures and logs extracted data (e.g., invoice name, company, total amount, line items) in Notion for tracking and analysis.

---

## ⚙️ Core Workflow Components

### 1. **Trigger**
- **Node:** `Gmail Trigger`  
- **Type:** `n8n-nodes-base.gmailTrigger`  
- **Function:** Monitors a Gmail inbox every minute for new messages with PDF attachments.  
- **Options:** Downloads attachments automatically.

---

### 2. **Attachment Handling**
- **Node:** `Edit Fields` – extracts attachment metadata (e.g., file names, message IDs).  
- **Node:** `Split Out` – splits multiple attachments into separate workflow items.  
- **Node:** `Merge` – merges attachment data with email metadata for combined processing.  

---

### 3. **Storage**
- **Node:** `Upload File (Google Drive)`  
  - Uploads each invoice PDF to a designated **Google Drive** folder.  
  - Automatically names the uploaded file based on the email subject.  

---

### 4. **Text Extraction**
- **Node:** `Download File (Google Drive)` – retrieves the uploaded PDF.  
- **Node:** `Extract from File` – extracts readable text content from the PDF.

---

### 5. **Invoice Validation**
- **Node:** `Invoice Controller (LLM)`  
  - Uses GPT-4 to determine whether the extracted text represents an actual invoice.  
  - Returns `"yes"` or `"no"`.  
- **Node:** `If`  
  - If *yes*: continues to parsing.  
  - If *no*: deletes the file from Drive using the `Delete File` node.

---

### 6. **AI-Powered Invoice Parsing**
- **Node:** `OpenAI Chat Model` – LLM used for structured parsing (`gpt-4.1-mini`).  
- **Node:** `Basic LLM Chain` – instructs the model to extract invoice fields:
  ```json
  {
    "invoice_name": "Invoice ABC-123",
    "company_name": "Acme Corp",
    "total_invoice_amount": 100000,
    "currency": "NGN",
    "line_items": [
      {"description": "Consulting services", "amount": 50000},
      {"description": "Software license", "amount": 45000},
      {"description": "Sales tax (VAT)", "amount": 5000}
    ]
  }

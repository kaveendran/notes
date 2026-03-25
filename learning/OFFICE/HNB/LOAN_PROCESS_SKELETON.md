
|HTTP Method|Endpoint|Purpose|
|---|---|---|
|POST|`/loan-application`|Submit a new loan application with initial documents|
|POST|`/loan-application/resubmit`|Resubmit documents that failed validation during Legal Review|
|POST|`/loan-application/upload`|Upload additional documents (optional/late upload)|
|GET|`/loan-application/{application_id}/status`|Query the current status of a loan application workflow|
|POST|`/loan-application/{application_id}/cancel`|Cancel or terminate the workflow for a loan application|
Customer -> API -> Storage -> Upload documents
API -> MainWorkflow -> Start DocumentProcessingWorkflow
DocumentProcessingWorkflow -> Process documents
DocumentProcessingWorkflow --Result--> MainWorkflow
MainWorkflow -> Start LegalReviewWorkflow
LegalReviewWorkflow -> Validate, Credit, Legal
LegalReviewWorkflow -> Notify user if missing/invalid
User resubmits -> API -> triggers new DocumentProcessingWorkflow
Loop until all documents valid -> Approval / Rejection

![](file:///C:/Users/sabesonk/AppData/Local/Microsoft/Windows/Clipboard/HistoryData/%7BEEA9B808-81CD-4754-8309-AD4FA95542A9%7D/%7B712DC912-BDA4-4150-B5F3-4D1405A94B1A%7D/ResourceMap/%7B4774D5D6-E2B1-4D14-A2E3-04395CF1C1D5%7D)



### **Step 1 — Setup Project**

-  Create FastAPI project structure
    
-  Setup SQLite DB + SQLAlchemy models
    
-  Configure Object Storage (local folder or MinIO)
    
-  Install Temporal Python SDK and run Temporal server locally (Docker)
    

---

### **Step 2 — Implement APIs**

-  POST `/loan-application` → upload documents + start workflow (single file upload and return path)
    
-  POST `/loan-application/resubmit` → upload new docs + send signal
    
-  POST `/loan-application/upload` → optional document upload
    
-  GET `/loan-application/{id}/status` → return current workflow status
    
-  POST `/loan-application/{id}/cancel` → terminate workflow
    
-  POST `/loan-application/{id}/retry` → trigger reprocessing
    

---

### **Step 3 — Implement Temporal Workflows**

-  `LoanApplicationWorkflow` → orchestrates child workflows and finalization
    
-  `DocumentProcessingWorkflow` → OCR / PDF parsing / extraction
    
-  `LegalReviewWorkflow` → validation, credit/legal check, user resubmission loop
    

---

### **Step 4 — Integrate DB + Storage with Workflows**

-  Save processed document metadata + validation results
    
-  Track workflow state in DB for API status queries
    
-  Store uploaded files in Object Storage, reference in DB
    

---

### **Step 5 — Notifications**

-  Integrate email/SMS notifications for:
    
    - Missing/invalid documents
        
    - Approval/rejection
        

---

### **Step 6 — Testing & POC Validation**

-  Test initial submission workflow
    
-  Test document processing failure & retry
    
-  Test user resubmission loop
    
-  Test credit & legal checks
    
-  Verify DB and workflow states are consistent
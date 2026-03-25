Objective: I am building a "Zero-Shot CI/CD Pipeline for Document AI" to classify Sri Lankan banking and legal documents (e.g., NIC, HNB_FORM, CRIB_REPORT, CEB_BILL). I need you to generate a fully functional, modular Python Jupyter Notebook that implements a 4-Phase pipeline to mathematically resolve semantic ambiguity and optimize zero-shot prompts using DSPy.

Tech Stack to Use:

Gemini  + file api uploads (for Phase 1 generation)

pydantic (for strict schema enforcement)

sentence-transformers and numpy (for Phase 2 semantic overlap math)

nomic (for Phase 3 visual taxonomy mapping)

dspy-ai (for Phase 4 prompt compilation and optimization using MIPROv2)

Architecture & Workflow Requirements:
Please generate the Jupyter Notebook cell by cell, adding markdown explanations before each cell so I can research and test the outputs step-by-step. Implement the following phases:

Cell 1: Environment Setup & Data Mocking

Write the pip install commands for the required libraries.

Create a mock Python dictionary or directory structure simulating 3 sample document OCR texts for at least 3 classes: CRIB_REPORT, HNB_BANK_STATEMENT, and NIC. (Make the CRIB and Bank Statement text somewhat overlapping to trigger our ambiguity resolver later).

Cell 2: Phase 1 - Config-Time Bootstrapping (The Generator)

Define a strict pydantic BaseModel for a document class definition. It MUST include: Description, Lexical_Attributes (list), Structural_Attributes (list), and Exclusion_Attributes (list).

Write a function bootstrap_attributes_from_samples(samples) that takes the mocked OCR text, calls an LLM, and forces the output into this Pydantic schema to generate rich Tri-Modal definitions for our classes.

Cell 3: Phase 2 - Semantic Validation (The Gatekeeper)

Load a lightweight sentence-transformers model (e.g., all-MiniLM-L6-v2).

Write a function resolve_semantic_overlap(taxonomy_dict, threshold=0.85) that embeds the Pydantic descriptions, calculates a pairwise Cosine Similarity matrix using NumPy, and flags any classes that overlap above the threshold.

Include a mock mechanism where, if an overlap is detected (e.g., between CRIB and Bank Statement), it triggers a secondary LLM call to rewrite the descriptions using "Negative Constraints" (what one has that the other does not).

Cell 4: Phase 3 - Taxonomy Visualization

Write the implementation for visualize_taxonomy_in_nomic(clean_taxonomy).

It should take the cleaned embeddings and push them to Nomic Atlas to generate a 2D interactive map. Include inline comments on how to configure the Nomic API key.

Cell 5: Phase 4 - DSPy Self-Optimization (The Compiler)

Define a dspy.Signature for DocumentClassificationSignature taking document_text as input and outputting document_class.

Create a mock validation dataset using dspy.Example containing a few ground-truth document-to-label mappings.

Configure the dspy.teleprompt.MIPROv2 optimizer. Set the metric to Exact Match.

Write the execution code to compile the module using the cleaned taxonomy from Phase 2 and the validation dataset.

Add the command to save the optimized module as optimized_srilankan_doc_classifier.json.

Constraints: * Write clean, asynchronous Python where applicable.

Make sure the DSPy configuration correctly injects the Phase 2 validated taxonomy descriptions into the context so the optimizer can use them as a baseline.

Output the code strictly formatted for a Jupyter Notebook (.ipynb logical flow).


GEPA : 
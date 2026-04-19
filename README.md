# FHIR Medallion Pipeline

A sophisticated Data Engineering pipeline that transforms raw HL7 FHIR (Fast Healthcare Interoperability Resources) data into a structured, semantic context layer for RAG-based Clinical AI.

This project implements the Medallion Architecture, ensuring data quality and traceability from raw ingestion to diagnostic-ready insights.

### Architecture: The Medallion Approach
🟫 Bronze (Raw): Ingestion of raw FHIR JSON resources (Observations, Patients, Encounters, etc.). Data is stored in its original semi-structured state to preserve full clinical fidelity.

⬜ Silver (Standardized): Cleansing, flattening, and normalization. FHIR resources are parsed, codes (LOINC/SNOMED) are mapped to human-readable text, and data is structured into relational-ready formats.

🟨 Gold (Semantic/Business): Production-ready clinical context. Data is optimized for Retrieval-Augmented Generation (RAG), with sliding-window chunking (250 words, 50-word overlap) to ensure high-recall vector search.

### Key Features
1. Multi-Resource Extraction: Dedicated handlers for Condition, Observation, MedicationRequest, CarePlan, Practitioner, and Immunization.

2. Semantic Transformation: Converts deeply nested FHIR JSON bundles into flattened, human-readable summaries for LLM consumption.

3. Vector Search Ready: Specifically designed to feed into high-performance vector engines like FAISS and ChromaDB.

4. Scalable ETL Logic: Implemented in Python with a modular structure, allowing for easy addition of new FHIR resource types.

### Project Structure

├── BRONZE/                   # Raw FHIR JSON data
├── SILVER/                   # Cleaned and flattened data frames
├── GOLD/                     # RAG-ready semantic context blocks
├── observation.ipynb         # Pipeline for clinical observations
├── medication_request.ipynb  # Pipeline for prescription history
├── patient_records.ipynb     # Holistic patient summary generation
└── ...                       # Specialized resource handlers

### Tech Stack

Language: Python
Data Structure: HL7 FHIR (JSON/NDJSON)
Frameworks: Pandas (ETL), NumPy, Sentence-Transformers
Development: Jupyter Notebooks / VS Code

### Performance & Evaluation

This pipeline was utilized as the primary data source for the Comparative Analysis of Embedding Models project, achieving 100% Recall across ~10,000 clinical chunks using BGE and MiniLM models.

### Contribution

This is the first real-world implementation of a FHIR-to-RAG pipeline for the R.M.C.B.A.T.A (RAG-Model Context-Based AI Teaching Assistant) ecosystem and the Comparative Analysis of Embedding Models project.

Maintained by: Rihan Behera
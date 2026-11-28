# ResumeMatch AI – Employer-Centric Resume-to-Job Description Matching Platform

## Project Overview

ResumeMatch AI is my MSc Capstone Project, completed as part of the Master of Data Science and Business Analytics programme at Asia Pacific University (APU), Malaysia.

The project focuses on developing an employer-centric platform that uses Natural Language Processing (NLP) and Explainable Artificial Intelligence (XAI) to match candidate resumes with job descriptions.

Traditional Applicant Tracking Systems (ATS) often rely on keyword-based matching. This can cause qualified candidates to be overlooked when they describe similar skills and experience using different words.

ResumeMatch AI addresses this challenge by combining semantic similarity, lexical retrieval, skill extraction, experience analysis and weighted scoring to rank candidates.

The platform also provides explanations to help recruiters understand the factors behind each candidate's matching score.

## Project Objectives

- Develop a hybrid resume-to-job-description matching system.
- Combine semantic and lexical retrieval techniques.
- Extract skills, years of experience and education information.
- Develop a weighted candidate scoring framework.
- Improve candidate ranking using cross-encoder re-ranking.
- Provide understandable explanations for matching results.
- Evaluate ranking, classification and explanation quality.
- Develop a working recruiter-facing web application.

## Technologies and Tools

**Programming and Development**
- Python
- Jupyter Notebook
- Google Colab

**Natural Language Processing**
- Sentence-BERT
- Sentence Transformers
- BM25
- Cross-Encoder
- TF-IDF
- Scikit-learn

**Backend and Frontend**
- FastAPI
- HTML
- CSS
- JavaScript
- Uvicorn

**Document Processing**
- PyPDF
- Python-docx

**Data Analysis**
- Pandas
- NumPy
- Matplotlib

**Explainable AI and Research Evaluation**
- SHAP
- LIME
- Counterfactual explanations
- Ranking evaluation metrics
- Classification evaluation metrics

## Dataset

The research uses the Candidate Matching Synthetic dataset from Hugging Face.

Dataset: https://huggingface.co/datasets/michaelozon/candidate-matching-synthetic

The dataset contains approximately 10,000 synthetic resume records.

It was used for research, skill vocabulary development and analysis. It is not directly used by the recruiter-facing application when analysing uploaded resumes.

### Dataset Overview

| Metric | Value |
|---|---:|
| Resume records | 10,000 |
| Unique job roles | 24 |
| Seniority levels | 3 |
| Industries | 10 |
| Average skills per resume | 6.49 |
| Average years of experience | 4.63 |

The research expanded the skill vocabulary to 151 entries. The notebook also includes a built-in fallback vocabulary when the research dataset cannot be downloaded.

## System Architecture

The implementation is organised into four main parts.

### Part A – Research and Model Development

This section uses the public synthetic dataset to build and examine the skill vocabulary.

It includes:
- Loading and exploring the research dataset.
- Extracting candidate skills.
- Analysing seniority-level distributions.
- Examining frequently occurring skills.
- Building a 151-entry skill vocabulary.
- Providing a fallback vocabulary for offline operation.

### Part B – Matching Engine

This section contains the main reusable functions used to analyse resumes against a job description.

**1. Document Parsing**

The system extracts text from:
- PDF
- DOCX
- TXT

**2. Skill Extraction**

The system identifies skills using a predefined vocabulary and regular-expression word-boundary matching.

It compares the skills found in a candidate's resume with those identified in the job description.

**3. Experience Extraction**

Regular expressions are used to identify years of experience in the resume and job description.

**4. Education Extraction**

The system identifies education levels using predefined keywords, including:
- Diploma
- Bachelor's degree
- Master's degree
- PhD or doctorate

**5. Semantic Similarity**

The system uses the pre-trained Sentence Transformer model:

`sentence-transformers/all-MiniLM-L6-v2`

Cosine similarity measures the semantic relationship between the job description and candidate resumes.

A TF-IDF similarity fallback is included when the Sentence Transformer model is unavailable.

**6. BM25 Lexical Retrieval**

BM25 measures lexical relevance between the job description and uploaded resumes.

This complements semantic similarity by considering matching terms.

**7. Cross-Encoder Re-Ranking**

The system uses:

`cross-encoder/ms-marco-MiniLM-L-6-v2`

The cross-encoder evaluates job-description and resume pairs together to improve candidate ranking.

For larger batches, it is applied to a shortlist of up to 20 candidates selected using semantic and BM25 scores.

### Part C – Final Scoring and Explainability

The matching engine combines five scoring components to calculate a final candidate score.

| Scoring Component | Weight |
|---|---:|
| Semantic similarity | 35% |
| BM25 lexical relevance | 15% |
| Skill coverage | 25% |
| Experience fit | 10% |
| Cross-encoder re-ranking | 15% |
| **Total** | **100%** |

The final score is presented as a percentage.

The application also provides:
- Candidate ranking.
- Individual scoring components.
- Matched skills.
- Missing or undetected skills.
- Candidate experience information.
- Plain-English explanations.

Education information is also extracted and displayed in the candidate results.

### Part D – Application and Launch

The matching engine is integrated into a FastAPI backend with an HTML, CSS and JavaScript frontend.

The application allows recruiters to:

1. Upload a job description.
2. Upload multiple candidate resumes.
3. Analyse the uploaded documents.
4. View candidates ranked by matching score.
5. Compare individual scoring components.
6. Review matched and missing skills.
7. Understand the reasons behind candidate rankings.

The main analysis endpoint is:

`POST /api/analyze`

The endpoint accepts a job description file and multiple resume files and returns structured JSON results.

The notebook also includes a launch mechanism that starts the FastAPI application in a background thread.

## Research Methodology

The research follows the CRISP-DM methodology:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modelling
5. Evaluation
6. Deployment

This methodology guided the research process, data preparation, model development, evaluation and application implementation.

## Experimental Results

The research compared different retrieval configurations:

- TF-IDF
- BM25
- Sentence-BERT
- Hybrid BM25 and Sentence-BERT

### 1. Ranking Performance

The thesis reports the following NDCG@10 results:

| Retrieval Configuration | NDCG@10 |
|---|---:|
| TF-IDF | 0.58 |
| BM25 | 0.65 |
| Sentence-BERT | 0.72 |
| Hybrid BM25 + Sentence-BERT | 0.76 |
| Hybrid with Cross-Encoder Re-Ranking | 0.79 |

The hybrid retrieval approach performed better than the individual baseline methods.

### 2. Recall Performance

The hybrid approach achieved a Recall@10 score of 0.68, compared with 0.48 for the classical baseline.

This indicates an improvement in identifying relevant candidates within the top ten results.

### 3. Classification Performance

The research reported a Macro-F1 score of 0.64 for the proposed hybrid approach, compared with 0.42 for the TF-IDF baseline.

### 4. Component Contribution Analysis

The ablation study examined how removing individual scoring components affected ranking performance.

The reported NDCG@10 reductions were:

| Removed Component | Performance Reduction |
|---|---:|
| Semantic similarity | 14.5% |
| Skill coverage | 10.5% |
| BM25 | 5.3% |
| Experience | 2.6% |

Semantic similarity had the largest contribution to ranking performance, followed by skill coverage.

### 5. Explainability Evaluation

The thesis evaluated explanation quality using three dimensions:

| Dimension | Evaluation Measure | Result |
|---|---|---:|
| Faithfulness | Comprehensiveness | 0.45 |
| Faithfulness | Sufficiency | 0.38 |
| Stability | Local Lipschitz coefficient | 0.32 |
| Plausibility | Mean user rating | 3.8 / 5 |
| Plausibility | Participants finding explanations helpful | 87% |

The plausibility evaluation involved 16 participants. These results are indicative and should not be considered conclusive for all recruiters.

### 6. Runtime Performance

The research measured the processing time for a batch of 20 resumes.

| Operation | Average Time |
|---|---:|
| PDF document parsing | 0.08 seconds |
| DOCX document parsing | 0.02 seconds |
| Skill extraction | 0.03 seconds |
| Semantic encoding | 0.31 seconds |
| BM25 scoring | 0.02 seconds |
| Cross-encoder re-ranking | 1.21 seconds |
| Full analysis with re-ranking | 2.1 seconds |
| Full analysis without re-ranking | 0.9 seconds |

The complete pipeline processed 20 resumes in approximately 2.1 seconds under the reported experimental environment.

## Explainable AI

Explainability is an important part of this research because recruitment decisions can significantly affect people's opportunities.

The thesis investigates different approaches to explaining matching results, including:

- Component-level score contributions.
- Matched and missing skill explanations.
- SHAP-based feature attribution.
- Counterfactual explanations.
- Faithfulness evaluation.
- Stability evaluation.
- Human assessment of explanation quality.

The counterfactual analysis demonstrates how missing skills can affect a candidate's matching score.

An important limitation is that adding a skill to a resume does not prove that the candidate genuinely possesses that skill. The system therefore supports recruiter decision-making rather than replacing human judgement.

## Limitations

The research identifies several limitations:

- The platform currently supports English-language resumes and job descriptions.
- Only textual information is considered.
- Public synthetic and quasi-synthetic datasets are used for evaluation.
- The system has not been integrated into a live Applicant Tracking System.
- Actual hiring outcomes are not measured.
- Public datasets may not represent all demographic groups, industries and geographical regions.
- Vocabulary-based skill extraction may miss skills that are not included in the vocabulary.
- The system cannot independently verify whether candidates genuinely possess the skills listed in their resumes.

The platform is intended as a decision-support tool. Final recruitment decisions should remain with human recruiters.

## Repository Structure

```text
ResumeMatch-AI-Employer-Centric-CV-Matching/
│
├── README.md
│
├── CP2_Final.ipynb
│
└── Documentation/
    └── MSc_Capstone_Final_Report.pdf
```

## Future Improvements

Potential areas for further development include:

- Supporting multiple languages.
- Improving skill extraction using trained Named Entity Recognition models.
- Expanding and improving the skill vocabulary.
- Improving hard-constraint handling for qualifications and certifications.
- Strengthening fairness and bias monitoring.
- Integrating with existing Applicant Tracking Systems.
- Testing with real-world recruitment data.
- Improving application deployment and scalability.

## Conclusion

ResumeMatch AI demonstrates how Natural Language Processing and Explainable AI can be combined to improve resume-to-job-description matching.

The platform integrates semantic similarity, BM25 lexical retrieval, cross-encoder re-ranking, structured information extraction and weighted candidate scoring.

The research results show that combining lexical and semantic methods can improve candidate ranking compared with the evaluated baseline methods.

By providing score breakdowns, matched and missing skills, and explanations, the platform aims to make recruitment matching more transparent and useful for recruiters.

## Author

**Mohammad Taha Nadwi**

MSc Data Science and Business Analytics  
Asia Pacific University of Technology and Innovation, Malaysia

GitHub: https://github.com/MohammadTahaNadwi

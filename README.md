
# KrishiMitra AI – Multilingual Agriculture Assistant

## 1. Project Overview

KrishiMitra AI is a multilingual agriculture question-answering prototype designed to retrieve agriculture-related information from a structured Indian agriculture advice dataset.

The system considers crop, region, season, category and answer language. Its main safety feature is Safe Abstention: it avoids giving recommendations when exact verified context is unavailable.

## 2. Project Objectives

- Build an agriculture-focused question-answering prototype.
- Support Indian languages available in the dataset.
- Retrieve agriculture advice using question similarity.
- Consider crop, region, season, category and answer language.
- Avoid potentially incorrect recommendations through strict filtering.

## 3. Technology Stack

- Python
- Google Colab
- Hugging Face Transformers
- Google mT5-small
- Pandas
- Python SequenceMatcher
- Gradio
- Google Drive

## 4. Dataset

Dataset: Indian Agriculture Advice Multilingual

Source: https://huggingface.co/datasets/vinod-anbalagan/indian-agri-advice-multilingual

Total records: 718

- Training: 487 records
- Validation: 109 records
- Testing: 122 records

A separate 100-item evaluation set was curated from held-out test data, covering 12 languages and 12 categories.

## 5. Data Preparation

- Dataset inspection and cleaning
- Language metadata inspection
- Selected record corrections and review
- Group-aware train, validation and test splitting
- CSV export and Google Drive backup
- Creation of a 100-item evaluation set

## 6. Small Language Model Experiment

Base model: google/mt5-small

Training configuration:
- Training steps: 60
- Epochs: 1
- Maximum input length: 256
- Maximum target length: 1536
- Batch size: 1
- Gradient accumulation: 4

### Model Limitation

The fine-tuned model did not produce reliable agriculture answers during generation testing. Therefore, it is documented as an experimental component and is not used as the final answer generator.

## 7. Retrieval-Based Assistant

The final demonstration uses a strict retrieval-based approach.

The system:
1. Accepts an agriculture question.
2. Filters the dataset using crop.
3. Checks the requested region and season.
4. Filters by agriculture category.
5. Filters by answer language.
6. Compares questions using Python SequenceMatcher.
7. Applies a similarity threshold.
8. Returns an answer only when the required context and similarity conditions are satisfied.

### Safe Abstention

If exact context is unavailable or similarity is below the threshold, the system returns a safe message instead of an unrelated recommendation.

## 8. Gradio Demonstration

The Gradio interface provides:
- Agriculture question input
- Crop selection
- Region selection
- Season selection
- Category selection
- Answer language selection
- Retrieved answer or safe-abstention message
- Similarity score and source information when a match is available

The demo runs through Google Colab using a temporary Gradio share link.

## 9. Evaluation and Testing

A 100-item curated evaluation set was used to investigate retrieval coverage.

### Strict Retrieval Evaluation

| Evaluation result | Count |
|---|---:|
| Total test questions | 100 |
| Exact-context matches | 0 |
| Safe abstentions | 100 |

This measures exact-context retrieval coverage on the selected test set. It is not a factual accuracy score.

Functional checks included empty-input validation and safe abstention when exact context was unavailable.

## 10. Limitations

- The fine-tuned mT5-small model did not generate reliable answers.
- Exact-context retrieval coverage was limited on the selected 100-item test set.
- SequenceMatcher measures textual similarity, not semantic correctness.
- Dataset language metadata may contain inconsistencies.
- Dataset answers have not all been independently fact-checked.
- The prototype should not replace advice from qualified agricultural experts.

## 11. Future Improvements

- Improve retrieval using multilingual semantic embeddings.
- Expand and independently validate the evaluation dataset.
- Improve language metadata validation.
- Increase exact-context coverage with verified agricultural data.
- Evaluate agricultural factual accuracy with expert-reviewed test cases.
- Further investigate suitable multilingual small language models.

## 12. Project Status

KrishiMitra AI has a working retrieval-based Gradio demonstration and a completed experimental mT5-small fine-tuning attempt.

The project demonstrates multilingual dataset preparation, model experimentation, strict context-based retrieval, evaluation and safe abstention.

Project: KrishiMitra AI
Category: Agriculture – Indian Languages
Model experiment: mT5-small
Final demo: Strict retrieval-based Gradio application

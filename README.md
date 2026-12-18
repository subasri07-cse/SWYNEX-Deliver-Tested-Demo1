
# SWYNEX – Deliver Tested Demo

## Project Overview
This project demonstrates a simulated Document Assistant
using Python and the supplied practice dataset.

## Tools Used
- Python
- Google Colab
- Pandas
- GitHub

## Input Data
File: practice-data.csv

Total records: 24

Required fields:
1. document_id
2. section
3. text
4. question
5. expected_answer

## Workflow
1. Load practice data.
2. Validate required columns.
3. Process document text.
4. Search relevant documents.
5. Display matching results.
6. Perform validation tests.

## Validation
T01 – Normal query: PASS
T02 – Empty query: PASS
T03 – Missing required column: PASS

## Assumptions
- Input data is fictional practice data.
- Each CSV record represents one document.
- Search uses keyword matching.

## Limitations
- This is a simulated document assistant.
- It does not use a large language model.
- Search results depend on keyword overlap.
- It is not connected to real accounts or databases.

## Reproducibility
Run the notebook in Google Colab.
Upload the supplied practice-data.csv file.
Execute the notebook cells in order.

# Construction Client Email NLP Extraction

Code supporting the paper submitted to ASCE Journal of Computing in Civil Engineering, Special Issue on Digital Twins.

## Contents

- `postcode_extraction.ipynb` — Hybrid Regex and NER pipeline for postcode extraction from construction client emails
- `complex_features_extraction.ipynb` — Rule-based extraction for U-value, fall, deck type and material specifications

## Dependencies

spaCy 3.8.14, en_core_web_sm 3.8.0, PyMuPDF, pytesseract, pandas, extract-msg, openpyxl

Install with:
pip install spacy extract-msg PyMuPDF pytesseract pandas openpyxl
python -m spacy download en_core_web_sm

## Setup

Both notebooks run in Google Colab. Before running, update the directory variable to point to your email data folder:

directory = "/content/drive/MyDrive/YOUR_DATA_FOLDER/Emails"

## Data

Email data is not included. The dataset was obtained through an industry collaboration with TaperedPlus Ltd and is subject to a confidentiality agreement. Requests can be directed to the corresponding author at g.salimi@tees.ac.uk

## Authors

Ghazal Salimi, Teesside University

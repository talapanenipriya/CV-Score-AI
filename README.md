# CV-Score-AI
AI-powered resume analyzer in Google Colab that matches skills and scores resume–job similarity using TF-IDF.
# ResumeIQ – AI-Powered Resume Analyzer

Compare a PDF resume with a job description, see which skills match or are missing, and get suggestions to improve. Runs entirely in Google Colab, with no local Python installation, paid APIs or API keys.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/ResumeIQ.ipynb)

## Features

- Upload a PDF resume and extract its text automatically
- Paste any job description
- Detect technical and soft skills in both
- See matching, missing and additional skills
- Get a similarity score using TF-IDF and cosine similarity
- Receive suggestions to improve the resume
- View a dashboard with a skills chart
- Download the analysis as an HTML report
- Clear errors for invalid PDFs and empty job descriptions

## Tech stack

Python, Google Colab, PyMuPDF, scikit-learn, pandas, Matplotlib, ipywidgets

## Getting started

1. Click **Open in Colab** above, or upload `ResumeIQ.ipynb` at [colab.research.google.com](https://colab.research.google.com).
2. Run the cells from top to bottom (**Runtime → Run all**).
3. In the last cell, upload your resume, paste a job description and click **Analyze resume**.
4. Click **Download report** to save the results.

To try it without your own files, tick **Use sample data**.

## How it works

1. PyMuPDF extracts text from the PDF.
2. Skills are matched against editable lists, including common alternative spellings.
3. TF-IDF turns both texts into weighted word vectors, and cosine similarity measures how alike they are.
4. Simple rules generate suggestions, such as missing sections or a lack of measurable results.

The dashboard shows two numbers:

| Metric | Meaning |
|---|---|
| Text similarity | How alike the wording of the resume and job description is |
| Listed job skills found | Share of the job's recognized skills that appear in the resume |

> **Disclaimer:** These scores are estimates. They are not a hiring decision or an official ATS score.

## Limitations

- Scanned or image-only PDFs are not supported (no OCR).
- Only skills included in the lists are detected.
- Matching is keyword-based, so it does not understand context or experience level.
- Designed for English text.

## Privacy

The resume is processed inside your Colab session, which runs on Google's servers. The notebook's code does not send it to any other AI service or API. Do not commit real resumes or generated reports to this repository.

## Future ideas

- OCR for scanned resumes
- DOCX support
- A larger skill list for more career fields
- Semantic matching with a free, open-source model

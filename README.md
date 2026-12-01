# pdf-data-extractor
A Python tool that reads a resume PDF, uses Google Gemini AI to pull out the name, email, phone, education and skills, and saves the result as clean JSON. Built with Python, pypdf and the Gemini API. Adaptable to other documents such as invoices.

## Setup

1. Install libraries:
   `pip install pypdf google-genai`

2. Open extract_resume.py and paste your Gemini API key on line 6.
   Never upload your key to GitHub.

3. Change the PDF name on line 33 and run:
   `python extract_resume.py`

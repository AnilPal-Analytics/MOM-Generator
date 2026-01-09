# 📝🤖 AI-Assisted Minutes of Meeting (MoM) Generator

An AI-powered Streamlit application that automatically converts unstructured meeting notes into **standardized, professional Minutes of Meeting (MoM)** using **Google Gemini**.  
The app supports **PDFs, DOCX files, and Images**, making it easy to generate MoMs from multiple input formats.

---

## 🚀 Project Overview

Creating Minutes of Meeting manually is time-consuming and error-prone.  
This application solves that problem by:

- Extracting text from meeting notes (PDF, DOCX, Images)
- Understanding the content using a Large Language Model (Gemini)
- Generating **well-structured, professional MoM** in a standardized format
- Allowing easy **copy-paste into Word or PDF**

---

## ✨ Key Features

- 📄 **Multi-format Support**
  - PDF documents
  - DOCX files
  - Images (PNG, JPG, JPEG)

- 🧠 **AI-Powered MoM Generation**
  - Automatically structures meeting notes
  - Identifies key discussions, decisions, and action items

- 📋 **Standardized Output Format**
  - Meeting Title
  - Agenda
  - Attendees
  - Date & Location
  - Key Discussions
  - Decisions Taken
  - Action Items
  - Deadlines
  - Next Meeting Details
  - Summary

- 📥 **Downloadable Output**
  - Export MoM as a `.txt` file
  - Easily convert to Word or PDF

- 🖥️ **User-Friendly UI**
  - Built using Streamlit
  - Simple sidebar upload & one-click generation

---

## 🛠️ Tech Stack

- **Python**
- **Streamlit** – Web UI
- **Google Gemini (Generative AI)** – Content generation
- **PyPDF** – PDF text extraction
- **python-docx** – DOCX text extraction
- **OCR (Images)** – Image text extraction
- **dotenv** – Environment variable management

---

## 📂 Project Structure

```text
MoM-Generator/
│
├── app.py                  # Main Streamlit application
├── pdfextractor.py         # PDF text extraction logic
├── docxextractor.py        # DOCX text extraction logic
├── imageextractor.py       # Image OCR logic
├── requirements.txt        # Project dependencies
├── .env                    # API key (not pushed to GitHub)
└── README.md               # Project documentation





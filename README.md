Invoice Extraction & Quality Control Service
Overview

This project is a small but realistic Invoice Extraction and Quality Control (QC) service that processes invoice PDFs, extracts structured data, validates it against defined schemas and business rules, and exposes the functionality through both a Python CLI and a REST API.

The system is designed to resemble real-world invoice ingestion pipelines used in finance and accounting workflows.

Features

Extracts structured data from invoice PDFs

Validates extracted data using schema and business rules

Generates quality control (QC) reports with errors and warnings

Python CLI for batch and single-invoice processing

REST API built with FastAPI

Modular and extensible backend design

(Bonus) Web-based QC console for human review

Data Extracted

Invoice Number

Invoice Date

Vendor Details

Line Items (description, quantity, unit price, total)

Subtotal, Tax, Grand Total

Currency

Validation & Quality Control

The system validates extracted data using:

Schema Validation

Required fields present

Correct data types and formats

Valid currency and numeric values

Business Rule Validation

Subtotal equals sum of line items

Total equals subtotal + tax

Invoice date is not in the future

Monetary values are non-negative

Each invoice produces:

Structured JSON output

QC report with errors and warnings

Overall data quality status

Project Structure
invoice-qc-service/
│
├── app/
│   ├── extractor/        # PDF text extraction logic
│   ├── validator/        # Schema & business rule validation
│   ├── models/           # Data models & schemas
│   ├── api/              # FastAPI routes
│   └── core/             # Shared utilities
│
├── cli/
│   └── invoice_cli.py    # Command-line interface
│
├── web/                  # (Bonus) QC web console
│
├── samples/              # Sample invoice PDFs
│
├── requirements.txt
├── README.md
└── main.py               # API entry point

Installation
Prerequisites

Python 3.9+

pip

Setup
git clone <repository-url>
cd invoice-qc-service
pip install -r requirements.txt

Usage
CLI Usage

Process a single invoice:

python cli/invoice_cli.py samples/invoice.pdf


Process multiple invoices:

python cli/invoice_cli.py samples/


Output:

Extracted structured data (JSON)

QC validation report

API Usage
Start the API Server
uvicorn main:app --reload

Endpoints
Upload Invoice
POST /invoices/upload


Response:

{
  "invoice_data": { ... },
  "qc_report": {
    "errors": [],
    "warnings": [],
    "status": "PASS"
  }
}

(Bonus) Web QC Console

The web-based QC console allows:

Uploading invoices via browser

Viewing extracted fields

Highlighting validation issues

Manual approval or rejection

This interface demonstrates a human-in-the-loop quality control workflow.

Design Principles

Modular and maintainable architecture

Schema-first validation approach

Reusable business logic across CLI and API

Designed for integration into ETL and data pipelines

Clean and readable Python code

Future Improvements

OCR support for scanned invoices

Confidence scoring for extracted fields

Asynchronous processing with task queues

Export to accounting systems

Role-based access for QC reviewers

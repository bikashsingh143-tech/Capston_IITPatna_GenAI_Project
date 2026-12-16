# AI-Powered Complaint Document Processing

Turn a folder of customer complaint documents into structured, review-ready case
records. This Python application extracts document text, uses a locally hosted
Qwen instruction model to analyze it, and creates a customer email and internal
case summary for each document.

> **Designed for local inference:** document analysis runs on your machine with
> PyTorch and Hugging Face Transformers. No hosted inference API is required.
> Keep `HF_HUB_OFFLINE=1` enabled to prevent Hugging Face Hub requests, and
> download the model before processing documents.

## What it does

For each supported document, the workflow:

1. Extracts text from a `.txt`, `.pdf`, or `.docx` file.
2. Identifies key case details, such as the customer, issue, complaint category,
   resolution, escalation requirement, and current status.
3. Drafts a professional customer email and an internal case summary.
4. Validates generated content against Pydantic data models.
5. Saves structured and human-readable outputs, then updates a consolidated CSV
   report.

Generated content is based on the source document. Missing details are marked
as unknown or unstated rather than treated as facts. Review all AI-generated
content before sending an email or taking action on a case.

## Project layout

```text
.
├── complaint_processor/       # Document loading, workflow, models, and outputs
├── data/                      # Input complaints (.txt, .pdf, .docx)
├── models/                    # Local model files (download separately)
├── output/                    # Generated reports and case files
├── tests/                     # Unit tests
├── main.py                    # Batch-processing entry point
├── requirements.txt
└── README.md
```

The repository includes sample complaint files in `data/`. The `models/` and
`output/` directories are created or populated locally and are not committed to
git.

## Requirements

- Python 3.10 or later
- A CPU-compatible PyTorch installation
- Python dependencies listed in `requirements.txt`
- The Qwen2.5-1.5B-Instruct model downloaded to your machine
- Several gigabytes of available memory for the default model

The default model files require several gigabytes of disk space. CPU inference
can take time; processing more documents concurrently may increase resource
use without improving throughput.

## Get started

Run these commands from the project root in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install torch --index-url https://download.pytorch.org/whl/cpu
py -m pip install -r requirements.txt
```

### Download the model

Model weights are not included in the repository. Download them once into the
default local model directory:

```powershell
hf download Qwen/Qwen2.5-1.5B-Instruct --local-dir models/Qwen2.5-1.5B-Instruct
```

If the `hf` command is not available in your environment, you can download with
the Python API instead:

```powershell
py -c "from huggingface_hub import snapshot_download; snapshot_download('Qwen/Qwen2.5-1.5B-Instruct', local_dir='models/Qwen2.5-1.5B-Instruct')"
```

After downloading, confirm the model files are present locally. With
`HF_HUB_OFFLINE=1`, the application will not fetch missing files from the Hub.

### Configure the application

Create a `.env` file in the project root (or set these values in your shell):

```ini
DATA_DIR=data
OUTPUT_DIR=output
HF_MODEL=models/Qwen2.5-1.5B-Instruct
HF_MAX_NEW_TOKENS=512
MAX_WORKERS=3
BATCH_SIZE=3
HF_HUB_OFFLINE=1
```

| Setting | Default | Description |
| --- | --- | --- |
| `DATA_DIR` | `data` | Folder containing input documents. |
| `OUTPUT_DIR` | `output` | Folder for the report and generated files. |
| `HF_MODEL` | `models/Qwen2.5-1.5B-Instruct` | Local model directory to load. |
| `HF_MAX_NEW_TOKENS` | `512` | Maximum number of new tokens generated per response. |
| `MAX_WORKERS` | `3` | Maximum number of documents processed concurrently. |
| `BATCH_SIZE` | `3` | Number of documents submitted in each batch. |
| `HF_HUB_OFFLINE` | Not set by default | Set to `1` to disable Hugging Face Hub access. |

Relative data and output paths are resolved from the project root. The number
of concurrent workers is capped by the batch size. Increasing either setting
can use more memory and CPU; tune them for your machine.

The `.env` file is ignored by git. Real environment variables take precedence
over values in `.env`.

### Add documents and run

Place complaint documents directly in the configured input folder, then run:

```powershell
py main.py
```

Supported formats are `.txt`, `.pdf`, and `.docx` (case-insensitive). Hidden
files and temporary Microsoft Word lock files are skipped. Unsupported files
are reported in the application log and not processed.

## Output files

The application writes the following files under `OUTPUT_DIR`:

```text
output/
├── final_report.csv
├── structured_data/
│   └── <document>_<extension>.json
├── customer_emails/
│   └── <document>_<extension>.txt
└── case_summaries/
    └── <document>_<extension>.txt
```

- **`final_report.csv`** — one row per discovered document, with processing
  status, extracted case fields, generated email and summary, output paths, and
  any error message.
- **`structured_data/`** — validated JSON containing the case, email, and
  summary.
- **`customer_emails/`** — rendered customer-facing email drafts.
- **`case_summaries/`** — rendered internal summaries, including the overview,
  issue, action taken, current status, and recommended next action.

Successful documents with all three valid output files are recognized on later
runs and skipped. The CSV report is refreshed as batches finish. A document
that cannot be read or processed is recorded as failed, while the rest of the
batch continues. The program exits with a non-zero status if any document in
the run fails.

## Supported document details and limitations

- **Text files:** reads UTF-8 (including UTF-8 with BOM), with Windows-1252 as a
  fallback.
- **PDF files:** extracts embedded text only; scanned/image-only PDFs are not
  OCR processed.
- **Word files:** extracts paragraph and table text from `.docx` files.
- **Generated JSON:** the model is prompted to follow a JSON schema, and the
  response is parsed and validated. Generation is not grammar-constrained, so
  malformed or schema-invalid output is reported as a processing failure.

The model runs on the CPU. Input documents and inference are not sent to a
hosted inference service by the application. Model downloads are a separate
setup step; use `HF_HUB_OFFLINE=1` to ensure runtime model loading does not
contact the Hugging Face Hub.

## Run the tests

With the project dependencies installed:

```powershell
py -m unittest discover -s tests -v
```

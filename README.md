# Intelligent Document Categorization System

This project implements an intelligent document categorization system using the BART Large CNN model for automatic document summarization and categorization. The system can process PDF, DOCX, and TXT files, extract their content, generate summaries, and categorize them into predefined categories.

## Features

- **Document Upload**: Supports PDF, DOCX, and TXT file formats
- **Automatic Text Extraction**: Extracts text from various document formats
- **AI-Powered Summarization**: Uses Facebook's BART Large CNN model for document summarization
- **Smart Categorization**: Automatically categorizes documents based on content analysis
- **Responsive Web Interface**: Modern, user-friendly web interface with drag-and-drop support
- **RESTful API**: Built with Flask for easy integration with other systems

## Prerequisites

- Python 3.8+
- pip (Python package manager)
- Git (optional, for cloning the repository)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd windsurf-project
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

4. Install additional system dependencies (Windows):
   ```
   pip install python-magic-bin
   ```

## Usage

1. Start the Flask development server:
   ```bash
   python app.py
   ```

2. Open your web browser and navigate to:
   ```
   http://localhost:5000
   ```

3. Drag and drop a document or click to browse and select a file (PDF, DOCX, or TXT).

4. The system will process the document, generate a summary, and categorize it.

## API Endpoints

- `POST /api/upload`: Upload a document for processing
  - Accepts: multipart/form-data with a 'file' field
  - Returns: JSON with document summary, category, and metadata

## Project Structure

```
windsurf-project/
├── app.py                 # Main Flask application
├── document_processor.py  # Document processing and AI logic
├── requirements.txt       # Python dependencies
├── README.md             # This file
├── static/               # Static files (CSS, JS, images)
├── storage/              # Processed documents storage
│   ├── HR/
│   ├── Legal/
│   ├── Finance/
│   ├── Technical/
│   ├── Confidential/
│   ├── Logs/
│   ├── Temp/
│   └── Archive/
└── templates/            # HTML templates
    └── index.html        # Main web interface
```

## Configuration

You can configure the following environment variables in a `.env` file:

```
FLASK_APP=app.py
FLASK_ENV=development
UPLOAD_FOLDER=uploads
MAX_CONTENT_LENGTH=104857600  # 100MB in bytes
```

## Customization

### Categories

You can modify the categories and their associated keywords in `document_processor.py`:

```python
self.categories = ["HR", "Legal", "Finance", "Technical", "Confidential", "Logs", "Temp", "Archive"]
self.keyword_mapping = {
    "HR": ["employee", "hire", "termination", "benefits"],
    # ... other categories ...
}
```

### Model Parameters

Adjust the summarization parameters in `document_processor.py`:

```python
summary = self.summarizer(chunk, max_length=100, min_length=30, do_sample=False)
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Facebook BART Model](https://huggingface.co/facebook/bart-large-cnn)
- [Flask](https://flask.palletsprojects.com/)
- [Bootstrap](https://getbootstrap.com/)

# ML Text Classifier

A production-ready machine learning pipeline for text classification with a Flask web interface, featuring automated data processing, feature engineering, and model deployment capabilities.

## Overview

**ML Text Classifier** is a comprehensive machine learning solution designed to classify text data using advanced NLP techniques. It combines Data Version Control (DVC) for reproducible pipelines, MLflow for experiment tracking, and a user-friendly Flask application for real-time predictions.

### Key Features

- **Automated Data Pipeline**: Complete data ingestion, preprocessing, and feature engineering workflow
- **MLOps Ready**: DVC integration for version control and reproducible pipelines
- **Experiment Tracking**: MLflow integration for tracking model performance and parameters
- **Text Preprocessing**: Advanced NLP techniques including lemmatization, stopword removal, and text normalization
- **Web Interface**: Flask-based REST API and web UI for model predictions
- **Containerized**: Docker support for easy deployment and scalability
- **Production Grade**: Includes error handling, logging, and best practices

## Project Structure

```
ml-text-classifier/
├── src/                          # Source code modules
│   ├── data/                      # Data processing pipeline
│   │   ├── data_ingestion.py     # Data loading and preparation
│   │   └── data_preprocessing.py # Data cleaning and transformation
│   ├── features/                  # Feature engineering
│   │   └── feature_engineering.py # Feature extraction and vectorization
│   ├── model/                     # Model training and evaluation
│   │   ├── model_building.py     # Model training logic
│   │   ├── model_evaluation.py   # Model evaluation metrics
│   │   └── register_model.py     # Model registration
│   └── visualization/             # Data and results visualization
├── flask_app/                     # Flask web application
│   ├── app.py                     # Main Flask application
│   ├── preprocessing_utility.py   # Text preprocessing utilities
│   ├── requirements.txt           # Flask app dependencies
│   └── templates/                 # HTML templates
│       └── index.html             # Web UI
├── data/                          # Data directory (gitignored)
│   ├── raw/                       # Raw data
│   ├── interim/                   # Preprocessed data
│   └── processed/                 # Final features
├── models/                        # Model artifacts (gitignored)
│   ├── model.pkl                  # Trained model
│   └── vectorizer.pkl             # Feature vectorizer
├── audit/                         # Predictions log
│   └── predictions.txt            # Prediction history
├── main.py                        # Main entry point
├── dvc.yaml                       # DVC pipeline configuration
├── params.yaml                    # ML pipeline parameters
├── Dockerfile                     # Docker configuration
├── compose.yaml                   # Docker Compose setup
├── pyproject.toml                 # Python project metadata
└── README.md                      # This file
```

## Requirements

- Python 3.13+
- pip or Poetry package manager
- Docker & Docker Compose (optional, for containerization)
- Git (for version control)

### Core Dependencies

- **Flask** 3.1.1+: Web framework for the prediction API
- **scikit-learn** 1.7.1+: Machine learning algorithms and preprocessing
- **nltk** 3.9.1+: Natural Language Toolkit for NLP tasks
- **numpy** 2.3.1+: Numerical computing
- **pandas** 2.3.1+: Data manipulation and analysis
- **mlflow** 2.8+: Experiment tracking and model registry
- **dvc** 3.61.0+: Data and pipeline versioning
- **python-dotenv** 1.1.1+: Environment variable management
- **dagshub** 0.5.10+: Data science collaboration platform

See `requirements.txt` for complete dependency list.

## Installation

### Option 1: Local Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ml-text-classifier.git
   cd ml-text-classifier
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download required NLTK data**
   ```bash
   python -c "import nltk; nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('averaged_perceptron_tagger')"
   ```

### Option 2: Docker Setup

```bash
docker compose up --build
```

The application will be available at `http://localhost:5000`

## Quick Start

### Running the ML Pipeline

Execute the complete data processing and model training pipeline:

```bash
dvc repro
```

This will run all stages defined in `dvc.yaml`:
- Data ingestion
- Data preprocessing
- Feature engineering
- Model building
- Model evaluation

### Running the Flask Application

1. **Start the development server**
   ```bash
   cd flask_app
   python app.py
   ```

   Or from the root directory:
   ```bash
   python main.py
   ```

2. **Access the web interface**
   - Open your browser and navigate to `http://localhost:5000`
   - Use the web UI to input text for classification

### Making Predictions via API

```bash
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "Your text here"}'
```

## Usage Examples

### Basic Text Classification

```python
import pickle
from flask_app.preprocessing_utility import preprocess_text

# Load the model and vectorizer
model = pickle.load(open('models/model.pkl', 'rb'))
vectorizer = pickle.load(open('models/vectorizer.pkl', 'rb'))

# Preprocess and predict
text = "Your text here"
processed_text = preprocess_text(text)
features = vectorizer.transform([processed_text])
prediction = model.predict(features)
```

### Running Individual Pipeline Stages

```bash
# Data ingestion
python src/data/data_ingestion.py

# Data preprocessing
python src/data/data_preprocessing.py

# Feature engineering
python src/features/feature_engineering.py

# Model training
python src/model/model_building.py
```

### Viewing Model Metrics

MLflow dashboard shows all experiment runs:

```bash
mlflow ui
```

Then visit `http://localhost:5000` to see model performance metrics.

## Use Cases

- **Sentiment Analysis**: Classify customer reviews as positive/negative/neutral
- **Document Classification**: Categorize support tickets, emails, or documents
- **Spam Detection**: Identify spam vs. legitimate messages
- **Intent Classification**: Determine user intent from text input
- **Topic Modeling**: Organize documents into predefined categories
- **Content Moderation**: Flag potentially harmful content

## Configuration

### ML Pipeline Parameters

Edit `params.yaml` to configure:

```yaml
data_ingestion:
  test_size: 0.2

feature_engineering:
  max_features: 5000

model_building:
  algorithm: "logistic_regression"
  hyperparameters:
    C: 1.0
    max_iter: 1000
```

### Environment Variables

Create a `.env` file in the root directory:

```env
MLFLOW_TRACKING_URI=http://localhost:5000
DVC_REMOTE=s3://your-bucket
FLASK_DEBUG=True
```

## Development

### Running Tests

```bash
pytest tests/
```

### Code Quality

```bash
pylint src/
black src/ --check
```

### DVC Visualization

```bash
dvc dag
dvc plots show
```

## Troubleshooting

### Common Issues

**NLTK data not found**
```bash
python -m nltk.downloader stopwords wordnet averaged_perceptron_tagger
```

**Model not found**
Ensure you've run the DVC pipeline:
```bash
dvc repro
```

**Port already in use**
```bash
flask run --port 5001
```

**GPU Support**
For GPU acceleration, install GPU-compatible versions:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

## Performance Metrics

The model performance metrics are tracked using MLflow and stored in `mlruns/`. Current benchmarks:

- **Accuracy**: Tracked in MLflow UI
- **Precision/Recall/F1**: Available in model evaluation
- **Training Time**: Logged for each experiment

## API Reference

### Endpoints

#### `/` (GET)
Home page with web interface

#### `/predict` (POST)
**Request:**
```json
{
  "text": "Your text to classify"
}
```

**Response:**
```json
{
  "prediction": "class_label",
  "confidence": 0.95,
  "processing_time_ms": 25
}
```

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Getting Started

For a beginner-friendly guide, see [GETTING_STARTED.md](GETTING_STARTED.md).

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Support

- **Documentation**: See [GETTING_STARTED.md](GETTING_STARTED.md)
- **Issues**: Report bugs via GitHub Issues
- **Discussions**: Join our community discussions

## Citation

If you use this project in your research, please cite:

```bibtex
@software{ml_text_classifier_2025,
  title = {ML Text Classifier},
  author = {Your Name},
  year = {2025},
  url = {https://github.com/yourusername/ml-text-classifier}
}
```

## Related Projects

- [scikit-learn](https://scikit-learn.org/) - Machine learning library
- [DVC](https://dvc.org/) - Data and ML version control
- [MLflow](https://mlflow.org/) - ML experiment tracking
- [Flask](https://flask.palletsprojects.com/) - Web framework

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and updates.

## Roadmap

- [ ] Add multi-language support
- [ ] Implement transfer learning with transformers
- [ ] Add batch prediction API
- [ ] Create Kubernetes deployment configs
- [ ] Add model explainability features

---

**Last Updated**: February 2025

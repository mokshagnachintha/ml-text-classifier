# Getting Started with ML Text Classifier

A beginner-friendly guide to get up and running with the ML Text Classifier project in minutes.

## Table of Contents

1. [Before You Start](#before-you-start)
2. [Installation](#installation)
3. [Your First Pipeline Run](#your-first-pipeline-run)
4. [Using the Web Interface](#using-the-web-interface)
5. [Making Your First Prediction](#making-your-first-prediction)
6. [Understanding the Project](#understanding-the-project)
7. [Next Steps](#next-steps)
8. [FAQ](#faq)

## Before You Start

### Prerequisites

Make sure you have installed:

- **Python 3.13 or higher**: [Download Python](https://www.python.org/downloads/)
- **Git**: [Download Git](https://git-scm.com/download)
- **pip** (usually comes with Python): Verify with `pip --version`

### Check Your Setup

Open your terminal/command prompt and run:

```bash
python --version
pip --version
git --version
```

You should see version information for all three commands. If not, install the missing software.

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/ml-text-classifier.git
cd ml-text-classifier
```

### Step 2: Create a Virtual Environment

A virtual environment keeps your project dependencies isolated from your system Python.

**On macOS/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

**On Windows (Command Prompt):**
```bash
python -m venv venv
venv\Scripts\activate
```

**On Windows (PowerShell):**
```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
```

You should see `(venv)` at the beginning of your terminal prompt. ✓

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This installs all required Python packages. ☕ (This might take a few minutes)

### Step 4: Download NLTK Data

The project uses NLTK (Natural Language Toolkit) for text processing. Download the necessary data:

```bash
python -c "import nltk; nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('averaged_perceptron_tagger')"
```

You're all set! ✓

## Your First Pipeline Run

Now let's run the complete ML pipeline to train the model.

```bash
dvc repro
```

This command will:

1. **Data Ingestion** - Load and prepare raw data
2. **Data Preprocessing** - Clean and normalize text
3. **Feature Engineering** - Convert text to numerical features
4. **Model Building** - Train the classification model
5. **Model Evaluation** - Evaluate model performance

### What to Expect

- First run takes 2-5 minutes depending on data size
- You should see output like:
  ```
  Running stage 'data_ingestion'...
  Running stage 'data_preprocessing'...
  Running stage 'feature_engineering'...
  Running stage 'model_building'...
  Running stage 'model_evaluation'...
  ```
- Files are created in the `data/` and `models/` directories
- The pipeline learns from your data and creates a trained model

**Congratulations!** 🎉 Your model is now trained.

## Using the Web Interface

### Starting the Flask Application

From the project root directory:

```bash
cd flask_app
python app.py
```

Or directly from the root:

```bash
python main.py
```

You should see:
```
* Running on http://127.0.0.1:5000
* Press CTRL+C to quit
```

### Opening the Web Interface

1. Open your web browser
2. Go to: `http://127.0.0.1:5000`
3. You should see the ML Text Classifier interface

### Making a Prediction

1. Enter text in the input box
2. Click "Classify"
3. See the prediction result with confidence score

Easy! 🚀

## Making Your First Prediction

### Via Web Interface (Recommended for Beginners)

Follow the steps above in "Using the Web Interface"

### Via Command Line (Advanced)

```bash
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "This is a great product! Highly recommended"}'
```

Expected response:
```json
{
  "prediction": "positive",
  "confidence": 0.92,
  "processing_time_ms": 15
}
```

### Via Python Code

```python
import requests

url = "http://localhost:5000/predict"
data = {"text": "Your text here"}
response = requests.post(url, json=data)
result = response.json()

print(f"Prediction: {result['prediction']}")
print(f"Confidence: {result['confidence']:.2%}")
```

## Understanding the Project

### Project Architecture

```
Your Text Input
       ↓
   [Flask App]  ← Web interface for users
       ↓
[Preprocessing]  ← Clean & normalize text
       ↓
[Vectorization]  ← Convert to features
       ↓
[ML Model]       ← Make prediction
       ↓
   Result
```

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `src/` | Source code for ML pipeline |
| `flask_app/` | Web application code |
| `data/` | Your data (ignored by git) |
| `models/` | Trained models (ignored by git) |
| `audit/` | Prediction logs |

### Key Files You Might Edit

| File | Purpose |
|------|---------|
| `params.yaml` | ML hyperparameters |
| `dvc.yaml` | Pipeline configuration |
| `flask_app/app.py` | Web interface logic |
| `src/features/feature_engineering.py` | Feature extraction |

## Next Steps

### 1. Understand the Data

```bash
# View raw data
head data/raw/your_data.csv

# View processed data
head data/processed/processed_data.csv
```

### 2. Experiment with Parameters

Edit `params.yaml` to change:

```yaml
feature_engineering:
  max_features: 5000  # Change this value

model_building:
  hyperparameters:
    C: 1.0  # Or adjust this
```

Then re-run the pipeline:

```bash
dvc repro
```

### 3. View Training Metrics

```bash
mlflow ui
```

Then open `http://localhost:5000` to see detailed metrics.

### 4. Modify the Web Interface

Edit `flask_app/templates/index.html` to customize the UI.

### 5. Add Your Own Data

Place your data in `data/raw/` and update the pipeline accordingly.

## FAQ

### Q: How do I know if my installation is correct?

**A**: Run this verification script:
```bash
python -c "
import flask
import sklearn
import nltk
import pandas
import numpy
print('✓ All dependencies installed')
"
```

### Q: My NLTK download failed. What do I do?

**A**: Try the manual approach:
```bash
python -m nltk.downloader stopwords wordnet averaged_perceptron_tagger
```

### Q: Can I stop the Flask app?

**A**: Yes! Press `CTRL+C` in your terminal.

### Q: My model predictions seem wrong. What should I do?

**A**: Common solutions:
1. Make sure you ran `dvc repro` to train the model
2. Check that your input text format matches training data
3. Review model metrics with `mlflow ui`

### Q: How do I use my own data?

**A**: 
1. Place your CSV file in `data/raw/`
2. Update `src/data/data_ingestion.py` if needed
3. Run `dvc repro` to retrain

### Q: Can I work without Docker?

**A**: Yes! Docker is optional. The local setup works great for development.

### Q: How do I reset my pipeline?

**A**: 
```bash
dvc repro --force
```

This will rerun all stages regardless of cache.

### Q: I made changes but nothing happens. Why?

**A**: 
1. Restart the Flask app if you modified `app.py`
2. Retrain the model with `dvc repro` if you changed feature engineering
3. Check the terminal for error messages

### Q: What if I get "Port 5000 already in use" error?

**A**: 
```bash
cd flask_app
python app.py --port 5001
```

Or find and kill the process using port 5000.

### Q: How do I update my dependencies?

**A**: 
```bash
pip install --upgrade -r requirements.txt
```

### Q: Can I contribute to this project?

**A**: Absolutely! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Troubleshooting

### Installation Issues

**"ModuleNotFoundError: No module named 'flask'"**
- Solution: Make sure virtual environment is activated and you ran `pip install -r requirements.txt`

**"Python version too old"**
- Solution: Upgrade Python to 3.13+ and create a new virtual environment

### Pipeline Issues

**"DVC requires git"**
- Solution: Make sure git is initialized: `git init`

**"Model file not found"**
- Solution: Run `dvc repro` first to train the model

### Flask Issues

**"Address already in use"**
- Solution: Kill the process or use a different port

**"Template not found"**
- Solution: Make sure you're running Flask from the correct directory

## Getting Help

- 📖 Read the full [README.md](README.md)
- 💬 Check [CONTRIBUTING.md](CONTRIBUTING.md)
- 🐛 Report issues on GitHub
- 🤝 Ask questions on GitHub Discussions

## What's Next?

Once you're comfortable:

1. **Customize** the pipeline for your own data
2. **Improve** model performance by tuning parameters
3. **Deploy** to production using Docker
4. **Contribute** improvements back to the project
5. **Build** your own variation

---

**Happy coding!** 🎉

Questions? Feel free to open an issue on GitHub or check the FAQ above.

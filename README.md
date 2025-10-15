## Diabetes Prediction Using ML Algorithms

An end-to-end Flask web app for predicting diabetes status (Non Diabetic, Prediabetic, Diabetic) from basic clinical metrics. The project includes a trained Decision Tree model, input validation, and a clean UI with pages for landing, testing, info, and results.

### Features
- **Flask web app** with routes for landing (`/`), test form (`/test`), info (`/info`), and prediction (`/predict`).
- **Trained model artifacts**: `diabetes_decision_tree_model.pkl` and `scaler.pkl` loaded at runtime.
- **Consistent preprocessing** mirroring training: zero-to-NaN replacement and mean imputation for selected fields; scaling via `StandardScaler`.
- **Form validation** with sensible ranges and contextual error messages for each field.
- **Evaluation utility** (`eval_metrics.py`) to assess model performance.

### Project Structure
```text
.
├── app.py                         # Flask application (serves UI and predictions)
├── eval_metrics.py                # Evaluation script for metrics on the dataset
├── diabetes_decision_tree_model.pkl
├── scaler.pkl
├── diabetes_new2.csv              # Dataset used for preprocessing and evaluation
├── templates/                     # Jinja2 templates
│   ├── landing.html
│   ├── index.html                 # Test form
│   ├── info.html
│   └── result.html
├── static/                        # Images and favicon
│   ├── diabetes_home.jpg
│   ├── diabetes.webp
│   ├── no-diabetes.webp
│   └── favicon.ico
├── Data Insights.ipynb            # Exploratory notebook(s)
├── train.ipynb                    # Training experimentation
└── temp/                          # Scratch data/notebooks (not required to run)
```

### Requirements
- Python 3.9+ (3.10/3.11 recommended)
- pip

### Quickstart (Local)
1. Clone the repository:
   ```bash
   git clone <your-repo-url>.git
   cd Diabetes_prediction_advanced
   ```
2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   # macOS/Linux
   # source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Ensure the following files exist in the project root:
   - `diabetes_decision_tree_model.pkl`
   - `scaler.pkl`
   - `diabetes_new2.csv`

   These are required at runtime by `app.py` and `eval_metrics.py`.

5. Run the web application:
   ```bash
   python app.py
   ```
   The app starts in debug mode by default and will be available at `http://127.0.0.1:5000/`.

6. Navigate to the UI:
   - Landing page: `http://127.0.0.1:5000/`
   - Test form: `http://127.0.0.1:5000/test`
   - Info page: `http://127.0.0.1:5000/info`

### Environment Variables
No environment variables are required. The Flask app runs with built-in defaults. If deploying, you may want to configure `FLASK_ENV` or `FLASK_DEBUG` as needed.

### Inputs and Validation
The prediction expects the following numeric inputs (validated ranges shown):

| Field    | Min | Max  | Unit   |
|----------|-----|------|--------|
| AGE      | 0   | 150  | years  |
| Urea     | 2.0 | 8.0  | mmol/L |
| Cr       | 40  | 120  | μmol/L |
| Glucose  | 70  | 200  | mg/dL  |
| Chol     | 3.0 | 7.0  | mmol/L |
| TG       | 0.5 | 6.0  | mmol/L |
| HDL      | 0.5 | 4.0  | mmol/L |
| LDL      | 0.3 | 4.9  | mmol/L |
| VLDL     | 0.2 | 16.0 | mmol/L |
| BMI      | 15  | 50   | kg/m²  |

Preprocessing mirrors training: zeros are treated as missing for select fields and imputed with column means, followed by scaling via the saved `StandardScaler`.

### Evaluating the Model
You can print a classification report and accuracy using the provided script:
```bash
python eval_metrics.py
```
If artifact loading fails due to environment or ABI issues, the script will fall back to training a simple Decision Tree on the dataset and report metrics on a held-out test set.

### Installing Dependencies
If `requirements.txt` is missing, generate it from your current environment:
```bash
pip freeze > requirements.txt
```
At minimum, you will need packages similar to:
```text
Flask
numpy
pandas
scikit-learn
joblib
```

### Running with Docker (Optional)
If you prefer containers, add a simple `Dockerfile` like:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```
Build and run:
```bash
docker build -t diabetes-app .
docker run -p 5000:5000 diabetes-app
```

### Deployment Notes
- For production, run behind a WSGI server (e.g., `gunicorn`) and disable debug.
- Ensure model artifacts and dataset files are packaged or available at expected paths.
- When deploying to services like Render, Railway, or Azure, set a start command such as `python app.py` (or a WSGI entrypoint), and map port 5000.

### How Others Can Access and Run This Project
1. Go to the GitHub repository page.
2. Click the green "Code" button and choose one of:
   - **Clone with HTTPS**: copy the URL and run `git clone <url>` in your terminal.
   - **Download ZIP**: click "Download ZIP", then extract locally.
3. Open a terminal in the project folder and follow the Quickstart steps above.
4. After `python app.py`, open `http://127.0.0.1:5000/` in a browser to use the app.

#### Alternative: GitHub Codespaces (No Local Setup)
- On the repo, click "Code" → "Codespaces" → "Create codespace on main".
- Once the dev container is ready, run:
  ```bash
  pip install -r requirements.txt && python app.py
  ```
- Forward port 5000 and open the preview URL.

#### Alternative: Docker
- Ensure Docker Desktop is installed.
- Use the Docker section above to build and run the containerized app.

### Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

### License
This project is currently unlicensed. If you intend to share or reuse, consider adding a license (e.g., MIT).



# Mushroom Vision

Mushroom Vision is an academic computer vision project that classifies mushroom photos. A React interface sends an uploaded image to a Flask API, which returns a predicted class, a confidence score, and descriptive information.

The frontend, backend, trained model artifacts, and experiment notebooks are maintained in this repository. Clone it once to get the complete project; no separate repositories or Git submodules are needed.

## How it works

1. The user selects an image in the browser and starts an analysis.
2. The frontend sends the image to `POST /predict` on the backend.
3. The backend resizes the image to 128 x 128 pixels and extracts HSV color histograms, GLCM statistics, Hu moments, HOG, LBP, and FAST keypoint statistics.
4. A saved scaler transforms the feature vector. The vector is reshaped and passed to the trained CNN.
5. A saved label encoder converts the prediction into a class name. The API adds description, region, and edibility metadata where available.

The CNN receives extracted features rather than raw image pixels. The confidence score describes one prediction; it is not the model's overall accuracy. The interface and most descriptive metadata are currently in Indonesian.

## Technology

| Component | Tools |
| --- | --- |
| Frontend | React 19, Vite 7, JavaScript/TSX, Lucide React |
| API | Python, Flask, Flask-CORS |
| Inference | TensorFlow/Keras, scikit-learn, joblib |
| Image processing | OpenCV, scikit-image, NumPy |
| Backend deployment | Gunicorn with the included `Procfile` |

## Repository layout

```text
CVCode/
|-- backend/                         Flask API and inference artifacts
|   |-- app.py                       Prediction endpoint and model loading
|   |-- best_mushroom_cnn.keras.part0
|   |-- best_mushroom_cnn.keras.part1
|   |-- best_mushroom_cnn.keras.part2
|   |-- mushroom_scaler_2.joblib      Scaler used by the API
|   |-- mushroom_le_2.joblib          Label encoder used by the API
|   |-- requirements.txt
|   `-- Procfile
|-- frontend/                        React application
|   |-- src/components/              Hero, navigation, and image scanner
|   `-- package.json
|-- Testing_Experiment/              Training notebooks and saved artifacts
|   |-- FIRST TEST/
|   |-- SECOND TEST/
|   |-- THIRD TEST/
|   `-- FOURTH_FINAL TEST/
|-- ONSITE TESTING/                   Sample images for manual testing
|-- linkDrive_dataset.txt            Empty dataset-link placeholder
|-- run.bat                          Windows launcher
`-- README.md
```

## Local setup

### 1. Install prerequisites and clone

You need Git, Python with `pip` and `venv`, and Node.js with npm. The locked Vite version specifies Node.js `^20.19.0 || >=22.12.0` in its engine requirements. Use a Python version compatible with TensorFlow on your platform; backend dependencies are currently unpinned and this repository does not define a tested Python version.

```bash
git clone https://github.com/Andysaputra1/CVCode.git
cd CVCode
```

The repository includes large model artifacts, so cloning can take time.

### 2. Set up the backend

From the repository root, create a virtual environment:

```bash
python -m venv .venv
```

Activate it in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or in macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies and start the API:

```bash
python -m pip install -r backend/requirements.txt
cd backend
python app.py
```

On first startup, `app.py` joins the three `.keras.part*` files into `backend/best_mushroom_cnn.keras`. Keep all three parts in the backend folder and allow disk space for both the parts and the assembled model. An existing assembled model is reused.

Wait for `Model load success.` in the terminal. The local API runs at `http://localhost:5000`. It exposes `/predict`; there is no homepage route at `/`.

### 3. Connect the frontend to the local API

The frontend currently uses a hardcoded Railway API address. For local development, open `frontend/src/components/Scanner/Scanner.tsx` and change `API_URL` to:

```tsx
const API_URL = "http://localhost:5000";
```

There is no environment-variable setting for this address. Starting the local backend alone does not redirect the frontend to it.

### 4. Start the frontend

Open a second terminal at the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open the URL printed by Vite, normally `http://localhost:5173`. Select an image from `ONSITE TESTING/`, then click the analysis button to request a prediction.

### Optional Windows launcher

After installing dependencies and setting the API address, run `run.bat` from the repository root with the Python virtual environment activated. It opens separate backend and frontend terminals.

The launcher does not install dependencies. Its summary currently prints port `3000` for the frontend; use the URL printed by Vite instead.

## API reference

### `POST /predict`

Send a `multipart/form-data` request with an image file in the `image` field. From the repository root:

```bash
curl -X POST http://localhost:5000/predict -F "image=@ONSITE TESTING/morchella.jpeg"
```

In Windows PowerShell, use `curl.exe` if `curl` resolves to a PowerShell alias.

A successful response has these fields:

| Field | Meaning |
| --- | --- |
| `name` | Predicted class from the saved label encoder |
| `confidence` | Numeric model score for the prediction; the UI multiplies it by 100 |
| `desc` | Description from the backend metadata, or a fallback |
| `region` | Region from the backend metadata, or a fallback |
| `edibility` | Edibility label from the backend metadata, or a fallback |

Errors return a JSON object containing an `error` message:

```json
{"error": "No image uploaded"}
```

| HTTP status | Meaning |
| --- | --- |
| `200` | Prediction completed |
| `400` | Missing image field or an image that cannot be decoded |
| `500` | Model loading, feature extraction, or prediction failed |

## Models and experiments

The API uses the model parts, `mushroom_scaler_2.joblib`, and `mushroom_le_2.joblib` in `backend/`. Other artifacts are retained for experiments and are not automatically selected by the API.

The final experiment notebook is `Testing_Experiment/FOURTH_FINAL TEST/AOL_CV_CNN_Manual_2.ipynb`. Earlier experiments are kept in adjacent folders. The dataset-link file is currently empty, so it does not provide a training dataset download.

The committed model parts and joblib files are regular Git files. Although `backend/.gitattributes` contains a Git LFS rule for complete `.keras` files, the included `.keras.part*` files do not match that rule and do not require an LFS download.

## Frontend commands

Run these inside `frontend/`:

| Command | Purpose |
| --- | --- |
| `npm ci` | Install dependencies from the lockfile |
| `npm run dev` | Start the development server |
| `npm run build` | Build the frontend into `dist/` |
| `npm run preview` | Preview the frontend build locally |
| `npm run lint` | Run the existing ESLint configuration |

The ESLint configuration targets JavaScript and JSX files. These commands do not provide a separate TypeScript type-checking step.

## Deployment configuration

When deploying from this combined repository, use `frontend/` as the frontend project root and `backend/` as the backend service root. The frontend build command is `npm run build`, with `dist/` as the output directory. Set `API_URL` to the deployed backend address before building.

The backend includes a `Procfile` that launches Gunicorn using the hosting environment's `PORT` value. Use that production entry point instead of the Flask debug server started by `python app.py`.

The previously documented frontend address is `https://computervision-indol.vercel.app/`. The frontend source currently points to `https://backendcv-production-c990.up.railway.app`. These addresses are recorded for reference; their availability has not been verified. Combining the source repositories does not automatically update existing hosting integrations.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Frontend cannot reach the API | Confirm `API_URL`, check that the backend is running, and read both terminal logs. |
| API reports `Model not loaded` | Read the startup error and confirm all model parts, the scaler, and the label encoder are present. |
| Assembled model is incomplete | Stop the backend, remove only the generated `backend/best_mushroom_cnn.keras`, and restart to rebuild it from the original parts. |
| Dependency installation fails | Check Python/platform compatibility with the packages; backend versions are not pinned. |
| Browser URL differs from the launcher message | Use the actual URL printed by Vite. |

## Limitations

This project is an educational demonstration. Predictions and edibility metadata must not be used to decide whether a mushroom is safe to eat. Image quality, unsupported classes, and differences from the training data can affect results.

## Authors

| Name | Student ID |
| --- | --- |
| Calvin Junaidy | 2702225865 |
| Janice Tiffany | 2702215630 |
| Andy Saputra | 2702234094 |

Developed for a Computer Vision course project. Frontend implementation by Andy Saputra.

## License

No license file is currently included in this repository.

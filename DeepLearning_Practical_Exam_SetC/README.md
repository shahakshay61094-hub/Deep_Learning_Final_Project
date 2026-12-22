# Deep Learning Practical Exam – Set C

This project follows the supplied practical exam PDF and includes five mini-projects:
1. ANN multi-class classification with the Wine Recognition dataset.
2. OpenCV colour processing, morphology, Sobel edges and Haar-cascade face detection.
3. CNN digit recognition on MNIST compared with an ANN baseline.
4. GRU time-series forecasting on Melbourne daily minimum temperatures.
5. Hugging Face fill-mask, question-answering and text-generation pipelines.
6. Results comparison, reflection and GitHub submission checklist.

## Setup (Windows / VS Code)

1. Install Python and VS Code with the Jupyter extension.
2. Extract this ZIP.
3. Open the extracted folder in VS Code.
4. Open a terminal in this folder and run:

```bash
python -m pip install -r requirements.txt
```

5. Open `DeepLearning_Practical_Exam_SetC.ipynb`.
6. Select your Python kernel and run cells from top to bottom.

## Datasets

- Wine: loaded directly from `sklearn.datasets.load_wine`.
- OpenCV: four scikit-image sample images plus one additional built-in scikit-image image.
- MNIST: loaded using `tensorflow.keras.datasets.mnist`.
- Melbourne temperatures: downloaded from the CSV URL inside the notebook.
- Transformer paragraphs: included in the notebook.

Internet is required for the Melbourne CSV and first-time Hugging Face model downloads.

## Outputs

The notebook saves plots and processed images in `outputs/`. The three trained model files are saved in the project root after their respective training cells run.

## Important

Model files and generated outputs are created by running the notebook; they are not pre-trained or fabricated in this ZIP. Review actual metrics and complete the reflection and time-spent fields using your own run.

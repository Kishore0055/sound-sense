# Sound Sense

**Author:** [Kishore B](https://huggingface.co/kishoreb0055)
### Discover the World Through Sound

Live demo: https://sound-sense-4q9zs2glyrzqgemqf8etxq.streamlit.app/

Sound Sense is an AI-powered environmental sound classification web application. It analyzes uploaded audio recordings and predicts the most likely sound category from the 50 classes included in the ESC-50 dataset.

## Project Overview

Environmental sounds provide useful information about our surroundings. Sound Sense uses a deep learning model to classify audio recordings into environmental sound categories such as animal sounds, weather, human sounds, household sounds, and mechanical sounds.

The project uses a fine-tuned Audio Spectrogram Transformer (AST) model for audio classification.

## Dataset

- **Dataset:** ESC-50 Environmental Sound Classification
- **Source:** Hugging Face
- **Number of recordings:** 2,000
- **Number of classes:** 50
- **Duration per recording:** 5 seconds
- **Original sample rate:** 44.1 kHz

The dataset contains environmental audio categories including animals, natural sounds, human activities, and machines.

## Model

**Architecture:** Audio Spectrogram Transformer (AST)

The AST model was fine-tuned for the 50 ESC-50 sound categories.

**Test accuracy: 94.25%**

The model achieved 377 correct predictions out of 400 test recordings. This result is based on the ESC-50 test split and does not guarantee the same accuracy on arbitrary real-world recordings.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Model Hub
- Streamlit
- Librosa / audio processing tools

## Screenshots

![Prediction history](assets/prediction-history.png)

## How to Use

1. Open the live application.
2. Upload an audio recording supported by the application.
3. Start the prediction.
4. View the predicted environmental sound category and its model score.

## Run Locally

Clone this repository:

```bash
git clone https://github.com/Kishore0055/sound-sense.git
cd sound-sense
```

Install the project dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run app.py
```

## Model Limitations

- The model predicts among the 50 categories available in ESC-50.
- Sounds outside these categories may be assigned an incorrect closest-match category.
- Real-world recording quality and background noise can affect predictions.
- Model scores should not be interpreted as guaranteed probabilities of correctness.

## Future Improvements

- Improve performance on real-world audio recordings.
- Evaluate unknown and out-of-dataset sounds.
- Add more environmental sound categories.
- Improve audio visualization and prediction explanations.

## Project Links

- **GitHub Repository:** https://github.com/Kishore0055/sound-sense

---

**Sound Sense — Environmental Sound Classification System**




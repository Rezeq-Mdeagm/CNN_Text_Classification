# CNN Text Classification

A convolutional neural network that sorts English sentences into two classes (label 0 or 1), written with Keras.

![Training and validation accuracy over 10 epochs](docs/images/accuracy.png)

*One run of `CNN.py`: 71.7% accuracy on the held-out 20%. Training accuracy reaches 100%, so the model overfits. Results vary between runs.*

## How it works

1. Tokenize the text, lowercase it and remove punctuation and very short words.
2. Turn each sentence into a padded sequence of 100 word indexes.
3. Train a 100-dimension embedding, a 1D convolution (128 filters, width 5), global max pooling and two dense layers for 10 epochs.
4. Predict labels for the test file and save them to `Results.csv`.

## Files

| File | Contents |
| --- | --- |
| `CNN.py` | Preprocessing, model, training and prediction |
| `ex3_train_data.csv` | Labelled sentences |
| `ex3_test_data.csv` | Sentences to classify |

## Run it

    pip install tensorflow pandas scikit-learn nltk beautifulsoup4
    python CNN.py

The script was written for Keras 2.

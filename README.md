# Spam Email Detection

This project demonstrates spam email detection using **text preprocessing** and an **LSTM neural network** in Python.

## Project Overview

The goal is to classify emails as **spam** or **ham (non-spam)**. The workflow includes balancing the dataset, cleaning text, visualizing frequent words, tokenizing text, and training an LSTM model for classification.

## Steps Performed

1. **Libraries Imported**
   - numpy, pandas, matplotlib, seaborn
   - string, nltk (stopwords)
   - wordcloud
   - tensorflow / keras
   - sklearn for train-test split

2. **Data Loading**
   - Loaded the dataset into a pandas DataFrame.

3. **Data Balancing & Visualization**
   - Downsampled ham emails to match the number of spam emails.
   - Visualized the distribution of balanced spam and ham emails.

4. **Text Cleaning**
   - Removed the word “Subject” from emails.
   - Removed punctuation.
   - Removed stopwords.

5. **Feature Analysis**
   - Visualized frequent words using WordClouds for spam and non-spam emails.

6. **Data Preparation**
   - Split data into training and test sets.
   - Tokenized and padded text sequences.
   - Converted labels to binary (spam = 1, ham = 0).

7. **Model Building & Training**
   - Built an LSTM neural network.
   - Compiled the model with binary crossentropy and Adam optimizer.
   - Used EarlyStopping and ReduceLROnPlateau callbacks.
   - Trained the model for 20 epochs with batch size 32.

8. **Model Evaluation**
   - Evaluated the model on the test set (loss and accuracy).
   - Plotted training and validation accuracy over epochs.

## Libraries Used

- Python 3.x
- numpy, pandas
- matplotlib, seaborn
- string, nltk, wordcloud
- tensorflow, keras
- scikit-learn




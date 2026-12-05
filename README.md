# Language Projects

A small collection of natural language processing and machine learning experiments.

## Projects

### Spam Detection

[`SPAMDetection.ipynb`](SPAMDetection.ipynb) demonstrates an introductory spam-filtering workflow using Python and scikit-learn.

The notebook covers:

- Creating and inspecting a small sample text dataset
- Cleaning messages with lowercase normalization and punctuation removal
- Converting text into TF-IDF features
- Training a Multinomial Naive Bayes classifier
- Splitting data into training and testing sets
- Predicting whether a new message is spam or ham
- Demonstrating an optional Gmail/IMAP email-processing workflow

## Getting started

### Requirements

- Python 3
- Jupyter Notebook or Google Colab
- `pandas`
- `scikit-learn`

The notebook installs the required Python packages with:

```bash
pip install pandas scikit-learn
```

### Run the notebook

1. Open `SPAMDetection.ipynb` in Jupyter Notebook or Google Colab.
2. Run the cells from top to bottom.
3. Review the dataset, cleaned text, TF-IDF feature shape, model predictions, and email-processing example.

## Email integration

The final notebook section shows how to connect to an IMAP email account, retrieve unseen messages, classify their plain-text bodies, and optionally collect predictions in `new_emails_corpus.csv`.

**Security warning:** the existing example contains placeholder credentials and should not be run with real passwords directly in notebook source code.

Before enabling email access:

- Use an app password or another provider-supported credential mechanism.
- Store secrets in environment variables or a secrets manager.
- Never commit an email password or app password to Git.
- Test against a dedicated mailbox or non-production folder.
- Review the deletion and folder-movement logic carefully before enabling it.
- Use manually verified labels before retraining the model with collected email text.

## Dataset limitations

The notebook’s built-in dataset contains only five examples, so its evaluation is primarily educational and is not reliable enough to judge real-world spam-filter performance.

A production-oriented classifier should use a larger, representative, and de-duplicated dataset containing legitimate and spam messages. Evaluation should report metrics such as precision, recall, F1 score, and false-positive rate, with a separate test set that was not used during training or TF-IDF fitting.

## Suggested improvements

- Replace the demo dataset with a larger labeled corpus
- Fit preprocessing and modeling through a scikit-learn pipeline
- Tune and evaluate the spam decision threshold
- Save trained pipeline artifacts for reuse
- Add explicit report and confusion-matrix metrics
- Add MIME charset handling and robust IMAP status checks
- Make mailbox copying, moving, and deletion separately configurable
- Add unit tests for text cleaning and email extraction

## Privacy

Email content can contain sensitive personal information. Keep real message exports private and consider removing identifying data before sharing datasets or model experiments.

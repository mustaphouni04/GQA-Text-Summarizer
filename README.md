# GQA-Text-Summarizer

This is a single-file implementation of a text summarizer using a transformer architecture with Grouped Query Attention (GQA).

## Description

This project is a self-contained script that implements a text summarization model. The model is a transformer-based sequence-to-sequence model that uses Grouped Query Attention for the multi-head attention mechanism. The model was trained on the CNN DailyMail dataset.

The entire implementation, including the model architecture, data processing, training loop, and inference logic, is contained within the `transformers_summarizer.py` file. This was done to make it easy to understand and use without having to navigate through multiple files and directories.

## What it does

The `transformers_summarizer.py` script can be used for both training a new text summarization model and for using a pre-trained model to summarize text.

- **Training**: The script includes a `train` function that can be used to train the model on a given dataset. The dataset is expected to be in a CSV format with "article" and "highlights" columns. The script also includes a `CNN_Dataset` class for loading the data.
- **Inference**: The script also includes a `generation_inference` function that can be used to generate summaries for given articles. The script loads a pre-trained model by default and uses it to summarize a sample article.

## How to run it

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/mustaphouni04/GQA-Text-Summarizer.git
    cd GQA-Text-Summarizer
    ```

2.  **Install the dependencies:**
    ```bash
    pip install torch pandas tiktoken tqdm einops
    ```

3.  **Run the script:**
    ```bash
    python transformers_summarizer.py
    ```
    This will run the inference on a sample article and print the summary.

    To train the model, you need to set the `train` variable to `True` in the script and provide the path to your training data.

## Single file packed

This project is intentionally packed into a single file for simplicity. All the components, from the attention mechanism to the training loop, are in `transformers_summarizer.py`.

## Credits

This project was inspired by the implementation of Grouped Query Attention in the following repository: [https://github.com/fkodom/grouped-query-attention-pytorch](https://github.com/fkodom/grouped-query-attention-pytorch)

# Buldr-AI-Backend

## Overview

Buldr-AI-Backend is a Flask-based backend application that provides paraphrasing and summarization services using pre-trained transformer models. The backend supports multiple endpoints to handle paraphrasing and summarization requests.

- **BERT_PARAPHRASING.py**: Contains code to perform paraphrasing using the BART model.
- **ChatGPT_Paraphraser.py**: Contains code to perform paraphrasing using a ChatGPT-based model.
- **main.py**: The main Flask application that exposes endpoints for paraphrasing and summarization.
- **SummarizationModel.py**: Contains code to perform text summarization using the mT5 model.
- **README.md**: Project documentation.

## Setup

1. **Clone the repository**

    ```sh
    git clone <repository-url>
    cd Buldr-AI-Backend
    ```

2. **Install dependencies**

    ```sh
    pip install -r requirements.txt
    ```

3. **Run the application**

    ```sh
    python main.py
    ```

## Endpoints

### Paraphrasing

- **GET /paraphraser**
  - **Description**: Paraphrases the given prompt.

- **Parameters**:
        -

prompt

 (string): The text to be paraphrased.
    - **Response**: JSON object containing the paraphrased text.

### Summarization

- **GET /summary**
  - **Description**: Summarizes the given prompt.

- **Parameters**:
        -

prompt

 (string): The text to be summarized.
    - **Response**: JSON object containing the summary.

### Example Request

```sh
curl -X GET "http://127.0.0.1:1234/paraphraser?prompt=This is the best application ever made"
```

## License

This project is licensed under the MIT License.

```

Feel free to modify the README as per your specific requirements.
Feel free to modify the README as per your specific requirements.

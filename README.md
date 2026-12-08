# Jargon Slayer

### Structured Information Extraction from Noisy Hinglish Textile Messages

## Project Overview

Jargon Slayer is an NLP-based project designed to convert informal, noisy Hinglish textile business messages into structured JSON data.

Textile businesses frequently communicate through informal messages containing abbreviations, spelling variations, mixed Hindi-English vocabulary, and incomplete sentences. This project aims to extract meaningful business information from these messages automatically.

## Objective

To build a language-model-based information extraction system that identifies six important fields from unstructured textile-related messages.

## Information Extracted

Each input message is converted into a JSON object containing:

| Field | Description |
|---|---|
| item | Fabric type |
| quantity | Numeric quantity |
| unit | meters, kg, pieces, or null |
| color | Fabric color |
| intent | order, price_check, or availability_check |
| delivery_date | Date in YYYY-MM-DD format or null |

## Dataset

The project uses Hinglish textile business messages containing informal expressions, fabric names, quantities, colors, and business-related intents.

- Training examples: 180
- Held-out test examples: 20
- Data includes textile-related vocabulary and variations in natural language.
- Both original and synthetic examples are used in dataset preparation.

## Methodology

1. Dataset preparation and organization.
2. Structured labelling of textile-related messages.
3. Preparation of training and held-out test examples.
4. Base model evaluation.
5. Model fine-tuning.
6. Inference on unseen messages.
7. Evaluation of extraction quality.

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Natural Language Processing (NLP)
- JSON
- Language Model Fine-tuning

## Project Structure

```text
jargon-slayer/
│
├── Jargon_Slayer.ipynb
├── Jargon_Slayer_Report.pdf
├── README.md
└── RESEARCH_LOG.md
```

## Sample Input

```text
bhai 125 meter teal georgette ka rate bhejo
```

## Expected Output

```json
{
  "item": "georgette",
  "quantity": 125,
  "unit": "meters",
  "color": "teal",
  "intent": "price_check",
  "delivery_date": null
}
```

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Execute the notebook cells in sequence.
3. Follow the data preparation and model training steps.
4. Test the model using sample Hinglish textile messages.
5. Review the generated structured JSON outputs and evaluation results.

## Evaluation

The project evaluates the model using held-out examples to examine its ability to extract the required fields accurately from unseen messages.

Refer to `Jargon_Slayer_Report.pdf` and the notebook for the experimental results.

## Deliverables

- Complete Google Colab notebook.
- Research log documenting the development process.
- Final project report.

## Conclusion

Jargon Slayer demonstrates how language models and NLP techniques can transform informal textile business communication into structured, machine-readable information, helping simplify data processing and business workflows.

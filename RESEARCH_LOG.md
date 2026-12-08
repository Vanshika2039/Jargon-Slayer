# Research Log – Jargon Slayer

## 1. Problem Identification

The objective of this project is to develop a system that extracts structured information from informal Hinglish textile business messages.

Real-world business messages often contain:
- Mixed Hindi and English words.
- Informal spelling and abbreviations.
- Different ways of expressing quantities.
- Fabric names and color variations.
- Price enquiries, availability checks, and order requests.

The challenge is to identify the correct information despite variations in how messages are written.

## 2. Defining the Output Schema

A fixed JSON schema was established with six fields:

1. `item`
2. `quantity`
3. `unit`
4. `color`
5. `intent`
6. `delivery_date`

The system is expected to return exactly one valid JSON object for each input message.

## 3. Dataset Preparation

A dataset of Hinglish textile-related messages was prepared.

The preparation process involved:
- Creating original textile business messages.
- Preparing labelled examples.
- Generating additional synthetic examples.
- Including different fabric types, colors, quantities, and business intents.
- Preparing separate held-out examples for testing.

**Dataset summary:**
- Training examples: 180
- Held-out test examples: 20

## 4. Data Labelling and Validation

Messages were labelled according to the predefined JSON schema.

Validation focused on:
- Correct fabric identification.
- Accurate quantity extraction.
- Correct unit identification.
- Color recognition.
- Correct intent classification.
- Consistent handling of missing information using null.

The expected output structure was checked against the defined schema.

## 5. Model Development

A language-model-based extraction workflow was implemented using Python and Google Colab.

The development process included:
- Preparing the training data in the required model input format.
- Formatting examples with the extraction instructions.
- Preparing the model for fine-tuning.
- Running the fine-tuning workflow.
- Generating structured outputs from input messages.

## 6. Base Model Evaluation

The initial model was evaluated using held-out examples before fine-tuning.

The objective was to understand its initial extraction performance and identify errors involving informal language, textile terminology, and structured output generation.

## 7. Fine-Tuning and Testing

The model was fine-tuned using the prepared training examples.

After fine-tuning, it was tested using held-out messages that were kept separate from the training data.

Testing focused on:
- Extraction accuracy.
- Handling of noisy Hinglish messages.
- Recognition of fabric names and colors.
- Quantity and unit extraction.
- Intent classification.
- Valid JSON generation.

## 8. Error Analysis

Model outputs were examined to identify possible extraction errors.

Important areas of consideration included:
- Missing or incorrectly identified fields.
- Confusion between similar textile terms.
- Incorrect quantity or unit extraction.
- Confusion between price enquiries and order requests.
- Incorrect handling of unavailable information.

## 9. Final Deliverables

The completed project contains:

- `Jargon_Slayer.ipynb` – Complete implementation and experimentation.
- `README.md` – Project overview, methodology, and instructions.
- `Jargon_Slayer_Report.pdf` – Final project report.
- `RESEARCH_LOG.md` – Documentation of the research and development process.

## 10. Conclusion

The project explores the application of language models to structured information extraction from informal textile business communication.

The development process covers dataset preparation, labelling, model fine-tuning, inference, evaluation, and error analysis.

The final objective is to make unstructured business messages easier to process by converting them into consistent JSON outputs.

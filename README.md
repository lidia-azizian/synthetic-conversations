# Synthetic Conversation Generation & Dataset Validation

A personal practice project exploring synthetic conversation generation
using the Gemini API, structured prompting, and Python.

## Project Overview

The project focuses on generating fictional WhatsApp-style conversations,
organizing the generated data, performing structural validation,
and presenting the results in different formats.

## Live Conversation Previews

Explore the generated conversations through a WhatsApp-inspired interface:

| Conversation | Communication Style | Preview |
|---|---|---|
| Friends planning a surprise birthday party | Casual, humorous | [View conversation](https://lidia-azizian.github.io/synthetic-conversations/previews/CONV_001.html) |
| Customer reporting a damaged online order | Professional, problem-solving | [View conversation](https://lidia-azizian.github.io/synthetic-conversations/previews/CONV_002.html) |
| University students working on a group assignment | Collaborative, task-oriented | [View conversation](https://lidia-azizian.github.io/synthetic-conversations/previews/CONV_003.html) |
| Tourist communicating with an Airbnb host | Friendly, informative | [View conversation](https://lidia-azizian.github.io/synthetic-conversations/previews/CONV_004.html) |
| Two friends resolving a misunderstanding | Emotional, conversational | [View conversation](https://lidia-azizian.github.io/synthetic-conversations/previews/CONV_005.html) |

All conversations are fictional and AI-generated.

## Tools and Technologies

- Python
- Google Colab
- Gemini 3.5 Flash Lite
- Pandas
- HTML and CSS
- JSON and CSV
- GitHub Pages

## Project Workflow

1. Define conversation scenarios, participants, and communication styles.
2. Design a structured prompt.
3. Generate conversations using the Gemini API.
4. Convert the generated data into a Pandas DataFrame.
5. Perform automated structural validation.
6. Create WhatsApp-inspired HTML conversation previews.
7. Export the dataset and validation results.

## Results

- 5 fictional conversations.
- 53 generated messages.
- 35 out of 35 structural validation checks passed.
- 5 interactive-browser HTML conversation previews.
- JSON and CSV dataset exports.

## Validation Checks

Each conversation was evaluated using seven predefined checks:

- Expected message count
- Participant consistency
- Correct conversation date
- Chronological timestamp order
- Sequential message IDs
- No empty messages
- No duplicate message text

These checks evaluate structural consistency rather than
overall dialogue quality.

## Project Files

| File | Description |
|---|---|
| [Synthetic_Conversation_Generation.ipynb](https://github.com/lidia-azizian/synthetic-conversations/blob/main/Synthetic_Conversation_Generation.ipynb) | Complete project notebook |
| [synthetic_conversations.json](https://github.com/lidia-azizian/synthetic-conversations/blob/main/synthetic_conversations.json) | Structured conversation data |
| [synthetic_conversations.csv](https://github.com/lidia-azizian/synthetic-conversations/blob/main/synthetic_conversations.csv) | Tabular conversation dataset |
| [validation_report.csv](https://github.com/lidia-azizian/synthetic-conversations/blob/main/validation_report.csv) | Automated validation results |
| [previews/](https://github.com/lidia-azizian/synthetic-conversations/tree/main/previews) | HTML conversation previews |

## Environment Setup

The notebook was developed in Google Colab.

Install the required Gemini SDK:

```bash
pip install google-genai
```

To run the notebook:

1. Open the notebook in Google Colab.
2. Add your Gemini API key to Colab Secrets as `GOOGLE_API_KEY`.
3. Enable notebook access to the secret.
4. Run the notebook cells in order.

Running the generation cell requires Gemini API access
and may produce different conversations.

An API key is not required to review the existing dataset,
validation results, or live conversation previews.

## Limitations

- The dataset is small and intended for practice purposes.
- Structural validation does not guarantee dialogue quality
  or naturalness.
- All conversations are fictional and AI-generated.

## Future Improvements

- Generate larger datasets with more diverse scenarios.
- Include multilingual and multi-day conversations.
- Introduce manual dialogue quality evaluation.

## Links

- [GitHub Repository](https://github.com/lidia-azizian/synthetic-conversations)
- [Project Website](https://lidia-azizian.github.io/synthetic-conversations/)

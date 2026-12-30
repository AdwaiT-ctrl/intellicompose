# IntelliCompose · Email drafting in Outlook

This fork of [aamir-xo/intellicompose](https://github.com/aamir-xo/intellicompose) brings together an Outlook task pane, Python email processing and experiments with GPT-2. The central workflow takes selected message text and prepares a draft inside the compose window.

## Explore the code

| Component | What to look for |
| --- | --- |
| [Outlook task pane](outlook-addon/src/taskpane/taskpane.ts) | Reading a selection, sending text and inserting a response into a message |
| [Node service](outlook-addon/server.js) | Express routes and calls into Python |
| [Flask application](app.py) | Request handlers for generation experiments |
| [Text preparation](preprocessing.py) | Preparing email text for modeling |
| [GPT-2 training](model_train.py) | Tokenization, packing text sequences and the PyTorch training loop |
| [Summarization](summarize.py) | Processing longer messages into shorter text |

## Data

The project cites the [Enron email dataset](https://www.kaggle.com/datasets/wcukierski/enron-email-dataset). Use synthetic messages when tracing the add-in workflow so personal correspondence stays out of development logs and model inputs.

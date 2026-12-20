# AI flight assistant with function calling

A Gradio assistant hands price questions to a Python function and feeds the result back to the model.

[Read the notebook](main.ipynb)

## Try it

Ask for a return flight to Paris, then try a city outside the table. Paris should cost $899 and an unknown route should stay unpriced.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.

Fares are fixed sample values. There is no live booking service.

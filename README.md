### Evaluate a Chatbot

A concise, notebook-first guide to evaluating a chatbot using LangSmith and OpenAI. You will:
- Create a small “golden” QA dataset
- Define simple metrics (correctness, conciseness)
- Run an evaluation across a target function (your app)
- Compare and track results in LangSmith


## Tech stack
- **Python**: 3.13+
- **Notebook**: Jupyter / any IPython-compatible environment
- **Libraries**: `langsmith`, `openai`, `ipykernel`


## Prerequisites
- Python 3.13+
- An **OpenAI API key**
- A **LangSmith** account and API key (free tier available)
  - Create an account at [LangSmith](https://smith.langchain.com)


## Setup
You can use either `uv` (recommended) or `pip`.

### Option A: Using uv (recommended)
1) Install uv (if you don’t have it):
   - macOS/Linux:
     - `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - Windows (PowerShell):
     - `powershell -c "iwr https://astral.sh/uv/install.ps1 -useb | iex"`
2) From the repo root:
   - `uv sync`
   - This will create and populate a local `.venv` from `pyproject.toml`.
3) Run commands inside the environment:
   - `uv run python -V`
   - `uv run jupyter lab` (or `uv run jupyter notebook`)

### Option B: Using pip/venv
1) Create and activate a virtual environment:
   - macOS/Linux: `python3.13 -m venv .venv && source .venv/bin/activate`
   - Windows: `py -3.13 -m venv .venv && .venv\\Scripts\\activate`
2) Install dependencies:
   - `pip install --upgrade pip`
   - `pip install ipykernel langsmith openai`


## Environment variables
Create a local `.env` (or export in your shell) with the following:
- `OPENAI_API_KEY`: your OpenAI key
- `LANGSMITH_API_KEY`: your LangSmith key
- Optional (recommended for full tracing):
  - `LANGCHAIN_TRACING_V2=true`
  - `LANGSMITH_ENDPOINT=https://api.smith.langchain.com`
  - `LANGSMITH_PROJECT=evaluate-a-chatbot` (or any project name you prefer)

Example (bash/zsh):
```bash
export OPENAI_API_KEY="sk-..."
export LANGSMITH_API_KEY="ls-..."
export LANGCHAIN_TRACING_V2=true
export LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
export LANGSMITH_PROJECT="evaluate-a-chatbot"
```

Security note: never commit real secrets to git.


## Run the notebook
- Open `notebooks/evaluate_a_chatbot.ipynb` in Jupyter Lab/Notebook or your editor (e.g., VS Code).
- Select the interpreter for the created virtual environment.
- Execute cells top-to-bottom.

What the notebook does:
- Creates a small QA dataset in LangSmith
- Defines two metrics:
  - Correctness (LLM-graded via OpenAI)
  - Conciseness (length-based heuristic)
- Defines a tiny “app” (`my_app`) using OpenAI with short, concise instructions
- Wraps it with a `target_function` that returns the shape evaluators expect
- Runs `client.evaluate(...)` and links you to the LangSmith comparison UI

You’ll see a link in the cell output to view results in LangSmith.


## Screenshots
Examples of result views used in the guide:

![Example 1](images/example_1.png)

![Example 2](images/example_2.png)

![Example 3](images/example_3.png)


## Customization
- Dataset: Edit the `dataset_examples` list to reflect your domain/questions.
- Metrics: Adjust prompts and logic in `correctness` and `conciseness`, or add your own (e.g., groundedness, tone, safety).
- Target function: Replace `my_app` with your real application call. Keep the `target_function` return format as `{ "response": <string> }` to match the evaluators.
- Models: Change the model name in `my_app` or metrics if needed.


## Troubleshooting
- Tqdm/IProgress warning in Jupyter:
  - If you see a message like “IProgress not found,” install widgets support:
    - `uv run pip install ipywidgets` (or `pip install ipywidgets`)
    - Restart the kernel after installing.
- Authentication errors:
  - Confirm `OPENAI_API_KEY` and `LANGSMITH_API_KEY` are set and available to the kernel (reopen Jupyter if you set them in a new shell).
- Notebook can’t find the interpreter:
  - Ensure you launched Jupyter from the environment (`uv run jupyter lab`) or selected the correct `.venv` as the kernel.
- `jupyter: command not found`:
  - Use an editor that runs notebooks (e.g., VS Code, Cursor) or install Jupyter locally:
    - `uv run pip install jupyterlab` (or `pip install jupyterlab`)


## Project structure
- `notebooks/evaluate_a_chatbot.ipynb`: main tutorial/guide
- `images/`: screenshots used by the guide
- `pyproject.toml`: dependencies and Python version
- `uv.lock`: lockfile for reproducible installs with uv


## Notes
- No license has been specified. If you plan to publish this project, consider adding a license.

# Python Track Lab 0: Local AI Model Setup

Setting up a free, open-weight AI model (Meta's Llama 3.2, 3B) on my own Windows laptop and talking to it from Python, with no cloud account or API key.

**Status:** Complete (December 10, 2026)

## Environment

| Component | Version / Detail |
|---|---|
| OS | Windows, PowerShell 5.1 |
| Python | 3.14.3 (managed by uv) |
| uv | 0.11.4 |
| Ollama | 0.40.21 |
| Model | `llama3.2:3b` (2.0 GB download) |
| Python library | `ollama` 0.6.5, installed in a project virtual environment |
| RAM | 128 GB |

## What I did

1. Confirmed Python and Ollama were installed (`py --version`, `ollama --version`).
2. Checked RAM in PowerShell to choose the right model size.
3. Downloaded the model with `ollama pull llama3.2:3b`. Ollama verified the file's SHA-256 digest before saving it.
4. Tested the model from the terminal with `ollama run llama3.2:3b`.
5. Checked hardware use with `ollama ps`.
6. Created a virtual environment with `uv venv` and installed the `ollama` library into it.
7. Ran the course's `check_setup.py` (provided by the instructor in Canvas), which confirmed the Python version, the library, and a live response from the model. Before the course file was available, I tested the setup with a stand-in script written with an AI assistant, and both passed.

![Setup check passing: Python 3.14.3, ollama library installed, and a reply from the local model](screenshots/lab0-03-setup-check-passed.png)

## Observations

`ollama ps` while the model was loaded:

| Size in memory | Processor split | Context window |
|---|---|---|
| 2.9 GB | 18% CPU / 82% GPU | 4096 tokens |

The model ran mostly on the GPU, with part of it offloaded to the CPU. My working guess is that the GPU's dedicated memory could not hold the whole model. I have not confirmed this yet.

The same prompt ("Say hello to a new student in one short sentence.") produced a different reply on each run, for example "Hello, welcome to our class!" and "Hello and welcome to our class, I'm excited to meet you!". The model's output is not fixed, even with identical input.

## Troubleshooting log

| Symptom | Cause | Fix |
|---|---|---|
| `Unknown command '/BYE'` | Ollama commands are case-sensitive | Typed `/bye` in lowercase |
| `error: externally-managed-environment` when running `py -m pip install ollama` | `py` pointed to a Python installed and managed by uv, which blocks direct package installs (PEP 668) | Created a project virtual environment with `uv venv` and installed with `uv pip install ollama`. Did not use `--break-system-packages`. |
| `.venv` created in my home folder | A `cd` into a folder that did not exist failed, and I ran the next commands anyway | Created the lab folder, rebuilt the environment there, then deleted the stray `.venv` |
| `No such file or directory: check_setup.py` | The file was never downloaded, then later saved inside `.venv\Scripts` | Checked the real file location with `Get-ChildItem` and moved it into the project folder |

## Security notes

- Ollama listens only on the local machine by default. I left `OLLAMA_HOST` unchanged so the model is not reachable from other devices on my network.
- The `.venv` folder is excluded from this repository with `.gitignore`.
- I read `check_setup.py` before running it. It only contacts Ollama on the local machine and does not write or delete files.
- Course files from the instructor are not included in this repository.
- No personal or sensitive data was used in any prompt.

## How to reproduce

```powershell
ollama pull llama3.2:3b
cd AI_Python_Track
uv venv
uv pip install ollama
.venv\Scripts\python.exe check_setup.py
```

`check_setup.py` is provided by the course and is not included here.

Expected result: three passing checks, a one-line reply from the model, and `All good! You are ready for Lab 1.`

## What I learned

- Running an AI model locally does not require a cloud account or API key. I can interact with the model directly through the terminal or a Python application.
- Model size, available memory, and hardware resources affect how an AI model runs. Using `ollama ps` helped me observe how processing was distributed between my CPU and GPU.
- Python virtual environments isolate project dependencies and prevent conflicts with system-managed Python installations.
- Verifying my current working directory before executing commands can prevent files and virtual environments from being created in unintended locations.
- Troubleshooting requires investigating error messages, identifying the underlying cause, and validating the solution rather than repeatedly executing the same commands.
- Running AI locally provides greater control over data privacy and network exposure, but secure configuration and responsible data handling are still necessary.

This lab established the foundation for integrating local AI models into future Python applications without relying on external AI services.

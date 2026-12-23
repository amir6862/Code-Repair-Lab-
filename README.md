# Code Repair Lab

Compare which kind of test feedback helps repair a broken Python function.

This is the demo for my research topic: Self-Repair of LLM-Generated Code Using Test Feedback.

## What it does

Paste a broken function and its test cases. The app tries to repair it in different ways,
runs the tests on each attempt, and shows the results side by side with a table and bar charts.
Each method gets up to 3 attempts.

| Method | What the model is given |
|---|---|
| Bare notice | Only that the code is wrong |
| Error message | The Python error (a wrong answer with no crash only gives AssertionError) |
| Failing test case | The failed test, expected value and actual value |
| Self-debug explanation | It explains the bug first, then fixes it |
| Blind resampling (control) | Only the task description, not the broken code |

The control shows whether repair does better than simply trying again.

## How to run

You need Python 3.10 or newer. Open a terminal in the project folder.

Windows (PowerShell):

    python -m venv .venv
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
    .venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    streamlit run app.py

macOS or Linux:

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    streamlit run app.py

## Demo mode

Demo mode is the default. It works without any API key and has 8 broken-code examples.

The repair attempts in demo mode are written by hand. The tests really run, so PASS and FAIL
are true for that code, but the differences between methods are only illustrative.
They are not experimental results.

## groq api key

you can get it free from  https://console.groq.com/authenticate

## Live mode (optional)

Turn on live mode in the sidebar and enter your own Groq or Gemini API key.
If you get an API error, check the model name, since these change over time.
The app does not save your key to disk.

## Safety

Code runs in a separate process with a 5 second timeout. This handles crashes and endless
loops, but it is not a security sandbox. Run the app on your own computer and only with
code you trust.

## Project structure

    app.py              Streamlit UI
    repair.py           repair methods and live model calls
    runner.py           runs code against the tests
    examples.py         demo examples
    requirements.txt    packages
    .streamlit/         color theme

## Author

Amir Abbas

GitHub: [github.com/amir6862](https://github.com/amir6862)

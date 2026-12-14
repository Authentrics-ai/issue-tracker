# Authentrics SDK — Issue Tracker

  This repository is the public home for reporting bugs, requesting features, and tracking
  known issues for the **Authentrics SDK** — a Python SDK for inspecting and maintaining
  machine learning training checkpoint sequences (static, activation, and correlation analyses,
  plus maintenance operations like checkpoint exclusion).

  This repo does not contain SDK source code. It exists solely to give users a transparent,
  searchable place to file and follow issues.

  ## Supported environments

  - **Python:** 3.11 – 3.13
  - **PyTorch:** 2.10.0 (via the `authentrics[torch]` extra)
  - **TensorFlow:** `tensorflow-cpu` 2.18.1+ (<3.0.0), via the separate `authentrics-tensorflow` package

  ## Documentation

  - **User guide / API reference:** https://app.authentrics.ai/docs/

  ## Reporting an issue

  Before opening a new issue, please search [existing issues](../../issues) to see if it's
  already been reported.

  When filing a bug, please include:

  - SDK version (`pip show authentrics` or equivalent)
  - Python version and OS
  - Framework and version (PyTorch 2.10.0 / TensorFlow-CPU 2.18.x)
  - A minimal reproducible example, if possible
  - The full error message / traceback

  ## Feature requests

  Feature requests are welcome — please open an issue describing the use case and the problem
  you're trying to solve, not just the proposed solution.

  ## Security issues

  Please do **not** file security vulnerabilities as public issues. Instead, email
  support@authentrics.ai.

  ## Support

  For account, billing, or access questions, contact info@authentrics.ai.

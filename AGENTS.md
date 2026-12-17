# Project instructions

The learner should never need to understand the plugin’s internal architecture to use it. Let the agent manage setup, storage and course continuity.

Use English for project documentation, command help, and instructions for contributors. Apply ASD-STE100, Issue 9, to this text. Use approved words and consistent technical terms. Give one instruction per step. Use the active voice. Use short sentences. Refer to the [ASD-STE100 specification](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf).

Do not add comments or explanatory docstrings to scripts, tests, or embedded scripts. Keep third-party license notices. Put explanations in the README. Put command help in the argument parser.

Keep the wiki in its source language. Keep source quotations, technical IDs, anchors, and saved references intact. Follow the [wiki instructions](wiki/AGENTS.md) for collection and review work.

ASD-STE100 applies to development. Use natural language in learner conversations. Use the learner’s language for setup and the course profile for lessons. Start standalone study in English. Change the language of instructions, explanations, and feedback only at the learner's request. Keep the English material for study in English.

Edit the plugin in `plugins/english-flow/`. Use Python 3.11 or later. Run these commands at the repository root.

```sh
python -m pip install -r requirements-dev.txt
python -B -m tools.packaging.restore_wiki
python -B -X utf8 -m unittest discover -s tests
python -B -X utf8 tests/check_wiki_mcp.py
```

The original screenshots, attachment files, and collection exports stay in `dados/` on the maintainer's collection computer. Keep them out of Git and the plugin packages. Use the published text edition to study, review, build, and test from a clone. Mass image review and OCR are on hold. [Installation](README.md) · [Build and review instructions](CONTRIBUTING.md)

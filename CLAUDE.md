# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A small learning project for LangChain. Currently a single script, `main.py`, builds an LCEL chain (`PromptTemplate | ChatGoogleGenerativeAI` (Gemini)) that summarizes a hard-coded biography. `README.md` is empty and there are no tests.

## Commands

Dependencies are managed with `uv` (Python >=3.14, see `.python-version`; lockfile is `uv.lock`).

- Install: `uv sync`
- Run: `uv run main.py`
- Add a dependency: `uv add <package>`
- Format: `uv run black .` and `uv run isort .` (both are project dependencies; no config, so defaults apply)

## Configuration

- `GOOGLE_API_KEY` is loaded from `.env` via `python-dotenv` (`load_dotenv()` at import time in `main.py`). `.env` holds a live key, so never print, log or commit it.
- The model name is set in `ChatGoogleGenerativeAI(...)` in `main.py`.

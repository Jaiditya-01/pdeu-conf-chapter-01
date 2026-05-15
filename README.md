# PDEU Conf Chapter 1: Deep Agent + System Prompt

This repository contains the materials for Chapter 1 of the DeepAgents workshop. It demonstrates how to build a domain-specific financial auditor agent for "Shree Manufacturing" using system prompts and the DeepAgents framework.

## Overview

The goal of this chapter is to understand how to:
- Define a specialized system prompt for a financial auditor.
- Use the `deepagents` framework to orchestrate an AI agent.
- Implement self-check mechanisms for agent responses.

## Prerequisites

- [uv](https://github.com/astral-sh/uv) installed.
- An OpenRouter API key.

## Setup

1. **Sync Dependencies:**
   ```bash
   uv sync
   ```

2. **Configure Environment:**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set your `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`.

## Usage

### Run the Auditor Agent

Perform a self-check:
```bash
uv run python main.py --self-check
```

Audit a specific account:
```bash
uv run python main.py "Audit the account for Gujarat Steel Corp."
```

### Run Tests

Ensure everything is working correctly:
```bash
uv run pytest
```

## Project Structure

- `main.py`: Entry point for the auditor agent.
- `audit_agent.py`: Implementation of the Shree Manufacturing auditor.
- `PROMPTS.md`: Collection of prompts used in this chapter.
- `tests/`: Unit tests for the agent and its components.

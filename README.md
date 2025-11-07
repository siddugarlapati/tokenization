# Tokenization

An educational notebook exploring tokenization in Large Language Models (LLMs).

## Overview

This project provides a deep dive into tokenization - the fundamental process that converts text into numerical tokens that LLMs can process. Understanding tokenization is crucial for understanding many of the quirks and limitations of modern language models.

## What You'll Learn

- **Why tokenization matters**: How it affects LLM behavior, from spelling to arithmetic
- **The trade-offs**: Why we use subword tokenization instead of character-level approaches
- **Practical implementation**: Working with UTF-8 encoding and byte-pair encoding (BPE)
- **Real-world examples**: Exploring how different languages and text types are tokenized

## Key Topics Covered

- The root causes of common LLM failures (spelling, string reversal, arithmetic)
- Language bias in tokenization
- Special tokens and glitch tokens
- UTF-8 encoding and Unicode handling
- Byte-pair encoding algorithm implementation
- Computational trade-offs between character-level and subword tokenization

## Getting Started

Open `tokenizer.ipynb` in Jupyter Notebook or JupyterLab to explore the interactive examples.

## Resources

- [Tiktokenizer](https://tiktokenizer.vercel.app) - Interactive tokenization visualizer
- [Unicode Introduction for Programmers](https://www.reedbeta.com/blog/programmers-intro-to-unicode/)

## Why This Matters

> "The real root of suffering? **Tokenization**."

From spelling errors to language bias, many LLM behaviors that seem mysterious can be traced back to how text is tokenized. This notebook helps demystify these issues.

---

*Educational material exploring the foundations of modern language models*

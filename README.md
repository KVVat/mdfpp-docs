# LLM Document Corpus

This repository is a corpus of Markdown documents extracted from PDFs (including text and images) and formatted to be easily readable as context for Large Language Models (LLMs).

## Folder Structure

Each folder corresponds to a single document source.
Within each folder, you will find the following contents:

- : The main Markdown file containing the document text, headings, tables, and image references.
- : A directory containing image files and extracted table images referenced within the Markdown file.

## Usage

This directory is designed to function as a knowledge base, enabling AI agents and LLMs to cross-reference and search across multiple documents.
By adding this repository as a `git submodule` to another project, AI agents can read and refer to this structured knowledge while staying up-to-date with document changes.

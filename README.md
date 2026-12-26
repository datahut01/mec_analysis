# Means–End Chain Extraction from Robotic Vacuum Cleaner Reviews

[View the system prompt](MEC_extraction_prompt.txt)

This repository contains the system prompt for extracting means–end chains (MECs) from consumer reviews of robotic vacuum cleaners.

## What the prompt extracts

The prompt asks the model to identify a product **attribute (A)** and the **consequence (C)** that the reviewer links to it. The model records a higher-level personal **value (V)** only when the review supports that interpretation. Otherwise, it retains the A–C link and sets the value to `null`.

The prompt also specifies how to record polarity, distinguish fulfilled from frustrated values, and quote supporting evidence directly from the review.

## Scope

The linked text file contains the system prompt only. The review text and the JSON output schema are supplied separately during extraction.

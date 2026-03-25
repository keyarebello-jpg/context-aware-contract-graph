# Context-Aware Contract Review

A legal engineering prototype that connects contract text, structured company context, and regulatory logic to identify compliance gaps in a way that is explainable, usable, and grounded in real-world drafting.

## Overview

This project demonstrates how contract review changes when you incorporate **counterparty context**.

Rather than assessing a contract in isolation, the system evaluates:

- the contract text
- the company’s operational profile (OSINT-style mapping)
- applicable regulatory frameworks

It then identifies where contractual provisions do not align with real-world regulatory exposure and operational risk.

## Structure

The application is organised into five layers:

1. **OSINT Profile**
   - Maps the company’s activities, infrastructure role, and dependencies

2. **Sample Contract**
   - A commercially plausible agreement that appears complete at first glance

3. **Regulatory Mapping**
   - Links regulatory frameworks (GDPR, PSD2, DORA, etc.) to required contractual provisions

4. **Analysis & Findings**
   - Evaluates the contract against the company profile and regulatory context

5. **OSINT-Informed Drafting**
   - Demonstrates how contract clauses change when informed by operational reality

## Key Idea

A contract that appears complete in isolation may be incomplete when assessed against:

- cross-border operations  
- data processing activities  
- infrastructure criticality  
- regulatory exposure  

This project makes that gap visible.

## Tech Stack

- Python
- Streamlit

## How to Run Locally

```bash
pip install -r requirements.txt
python3 -m streamlit run app/streamlit_app.py

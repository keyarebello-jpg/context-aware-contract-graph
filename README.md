# Context-Aware Contract Review

A legal engineering prototype that evaluates contracts using company context and regulatory mapping.

## Overview

This project shows how contract analysis changes when you move beyond the document itself.

It combines:
- contract text  
- a structured company profile (OSINT-style)  
- relevant regulatory frameworks  

to identify where contractual provisions do not align with real-world operational and regulatory risk.

## Structure

- **OSINT Profile** — maps company activities and risk signals  
- **Sample Contract** — a realistic but incomplete agreement  
- **Regulatory Mapping** — links regulations to contract requirements  
- **Analysis & Findings** — identifies misalignment  
- **OSINT-Informed Drafting** — shows improved clauses  

## Key Idea

A contract that appears complete in isolation may be incomplete when assessed against the counterparty’s actual operations.

## Tech Stack

- Python  
- Streamlit  

## Run Locally

```bash
pip install -r requirements.txt
python3 -m streamlit run app/streamlit_app.py

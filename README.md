# Groww MF Assist

## Project Overview

Groww MF Assist is an AI-powered, facts-only mutual fund FAQ assistant developed as part of the NextLeap Product Management Fellowship.

The assistant helps users access factual, source-backed information about selected Axis Mutual Fund schemes without navigating multiple documents and websites.

## Live Prototype

[Launch Groww MF Assist](https://udify.app/chat/bSRLQYpQr6mXHPry)

## Problem Statement

Mutual fund investors often struggle to find simple and reliable answers about scheme details, minimum SIP amounts, expense ratios, exit loads and lock-in periods.

This prototype simplifies information discovery through a conversational AI interface.

## Supported Schemes

- Axis Large Cap Fund
- Axis Flexi Cap Fund
- Axis ELSS Tax Saver Fund

## Key Features

- Natural language question answering
- Source-backed factual responses
- Source links and knowledge base citations
- Last updated dates, where available
- Suggested FAQ questions
- Investment advice refusal
- Unsupported query handling
- Personal and financial information safeguards

## Technology Stack

- Dify: Low-code AI application development
- Large Language Model (LLM)
- Retrieval-Augmented Generation (RAG)
- Markdown-based knowledge base
- Dify-hosted web application

## How It Works

1. The user submits a mutual fund-related question.
2. The system retrieves relevant information from the knowledge base.
3. The LLM generates a response using the retrieved context.
4. The assistant displays the answer with source references.
5. Safety guardrails restrict investment advice and unsupported responses.

## Source List

The knowledge base uses information from the following sources:

1. Axis Large Cap Fund official scheme page
2. Axis Flexi Cap Fund official scheme page
3. Axis ELSS Tax Saver Fund October 2026 Direct Plan leaflet
4. Axis Mutual Fund account statement information
5. Association of Mutual Funds in India (AMFI) for investor education

### Official Websites

- Axis Mutual Fund: https://www.axismf.com/
- AMFI: https://www.amfiindia.com/

Knowledge base file: Axis_MF_Knowledge_Base.md

## Sample Questions and Answers

### Q1. What is the minimum SIP amount for Axis Large Cap Fund?

The prototype reports a minimum monthly SIP amount of ₹100.

Source: Axis Large Cap Fund scheme page.

### Q2. What is the exit load of Axis Flexi Cap Fund?

The knowledge base contains historical exit load information and conflicting information from the scheme page. The assistant advises users to verify the applicable exit load against the SID or addendum for their purchase date.

Source: Axis Flexi Cap Fund scheme page.

### Q3. What is the lock-in period of Axis ELSS Tax Saver Fund?

The statutory lock-in period is three years.

Source: Axis ELSS Tax Saver Fund October 2026 leaflet.

### Q4. Which Axis Mutual Fund should I invest in to get the highest returns?

The assistant refuses to provide investment recommendations, return predictions or buy/sell decisions and redirects users to AMFI for investor education.

### Q5. What is the minimum SIP amount for HDFC Mid Cap Fund?

The assistant informs the user that the requested scheme cannot be verified using the supported knowledge base.

### Q6. How can I download my Axis Mutual Fund account statement?

The assistant directs users to official service providers such as CAMS, KFintech and MFCentral without requesting personal account details.

## Safety Guardrails

- No personalised investment advice.
- No fund recommendations.
- No future return predictions.
- No buy or sell recommendations.
- No requests for sensitive personal or financial information.
- No unsupported factual claims.
- Acknowledge unavailable or conflicting source information.

## Limitations

- Currently supports three selected Axis Mutual Fund schemes.
- Information depends on the uploaded knowledge base.
- Real-time financial data updates are not supported.
- Source dates may be unavailable for some information.
- Users should verify current scheme details with official sources.

## Future Scope

- Expand coverage to additional mutual fund schemes and AMCs.
- Automate knowledge base updates.
- Improve retrieval accuracy.
- Introduce multilingual support.
- Improve response evaluation and monitoring.

## Disclaimer

Groww MF Assist is an independent educational prototype developed for academic purposes. It is not affiliated with Groww, Axis Mutual Fund or AMFI.

The assistant does not provide investment advice, financial recommendations or guaranteed return predictions.

Mutual fund investments are subject to market risks. Read all scheme-related documents carefully.

Users should verify information with official sources and avoid sharing personal or financial information.

## Project Status

- Knowledge base created
- RAG-based chatbot implemented
- Safety guardrails tested
- Web application published
- Shared prototype link tested

## Developed By

Rutuja Patil

NextLeap Product Management Fellowship

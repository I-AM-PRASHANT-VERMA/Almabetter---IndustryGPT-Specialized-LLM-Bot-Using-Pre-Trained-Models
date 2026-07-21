<div align="center">

<img src="assets/industrygpt-chatbot-banner.webp" alt="Retail customer using a chatbot" width="720" />

# 🛒 IndustryGPT: Retail E-commerce Customer Support Bot

**Individual Project** &nbsp; • &nbsp; **Qwen2.5 3B Instruct** &nbsp; • &nbsp; **QLoRA 4-bit Fine-Tuning**

</div>

## Overview

IndustryGPT is a customer-support chatbot for common retail and e-commerce questions. It is designed for situations such as damaged items, refunds, late deliveries, failed payments, returns, exchanges, invoices, account access, and complaints.

The project uses `Qwen/Qwen2.5-3B-Instruct` as the base model. It is fine-tuned with QLoRA in 4-bit mode using cleaned customer-support conversations from the Bitext dataset. The purpose is not to replace a real order-management system. The chatbot gives practical guidance while avoiding made-up order updates, phone numbers, websites, payment details, and account credentials.

## Notebook

Open the notebook in Google Colab:

[Retail E-commerce_Qwen25_3B_QLoRA_Customer_Support_Bot.ipynb](Retail%20E-commerce_Qwen25_3B_QLoRA_Customer_Support_Bot.ipynb)

## Project Workflow

| Step | Work completed |
| --- | --- |
| Dataset review | Loaded the Bitext customer-support dataset and reviewed its columns, categories, intents, and missing values. |
| Data cleaning | Removed profanity, unsafe sensitive patterns, placeholder-heavy text, broken responses, and unsuitable answer lengths. |
| Model adaptation | Loaded Qwen2.5 3B in 4-bit mode and trained LoRA adapters with QLoRA. |
| Model persistence | Saved the adapter, tokenizer files, checkpoints, and settings in Google Drive. |
| Evaluation | Included a base-model and fine-tuned-model comparison on customer-support questions. |
| Demo | Added a Gradio interface for live chatbot testing. |

## Model and Data

| Item | Details |
| --- | --- |
| Industry | Retail and E-commerce |
| Base model | `Qwen/Qwen2.5-3B-Instruct` |
| Fine-tuning method | QLoRA 4-bit |
| Dataset | `bitext/Bitext-customer-support-llm-chatbot-training-dataset` |
| Training environment | Google Colab with GPU |
| Interface | Gradio |

## Using the Saved Model

The first full notebook run trains the LoRA adapter and saves it in Google Drive. After that, training does not need to be repeated for a normal demo.

For a later session, run the installation, Drive mounting, configuration, saved-adapter loading, and Gradio cells. The base Qwen model is downloaded again when a new Colab runtime starts, while the fine-tuned adapter is loaded from Drive.

## Scope and Limitations

This is a project chatbot, not a live store support system. It does not connect to order databases, courier services, payment gateways, refund records, or customer accounts. It should therefore guide the user through a likely support process instead of claiming an exact order or payment status.

## Repository Contents

```text
.
├── Retail E-commerce_Qwen25_3B_QLoRA_Customer_Support_Bot.ipynb
├── assets/
│   └── industrygpt-chatbot-banner.webp
├── README.md
└── .gitignore
```

## Live Demonstration

The notebook includes a Gradio chatbot interface for the live project demonstration. The saved adapter is loaded from Google Drive before launching the interface.

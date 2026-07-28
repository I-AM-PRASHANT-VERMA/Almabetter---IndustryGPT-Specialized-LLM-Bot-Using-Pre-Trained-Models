<div align="center">

<img src="assets/industrygpt-chatbot-banner.webp" alt="Retail customer using a support chatbot" width="720" />

# 🛒 IndustryGPT: Retail E-commerce Customer Support Bot

**Individual Project** &nbsp; • &nbsp; **Qwen2.5 3B Instruct** &nbsp; • &nbsp; **QLoRA 4-bit Fine-Tuning**

</div>

## 📌 Project Overview

IndustryGPT is a retail and e-commerce customer-support chatbot built for questions about orders, delivery, payments, refunds, returns, exchanges, invoices, accounts, and complaints. The project fine-tunes `Qwen/Qwen2.5-3B-Instruct` with QLoRA so that only a small adapter is trained and stored, while the original base model remains unchanged.

The bot is designed to give useful support guidance without pretending that it can access private order records or live store systems. Product availability, prices, store locations, and other queries that need a current catalogue or business database are outside the present scope.

## 📓 Notebook

[Open the project notebook](Retail%20E-commerce_Qwen25_3B_QLoRA_Customer_Support_Bot.ipynb)

## 🧠 Model and Dataset

| Item | Details |
| --- | --- |
| Industry | Retail and E-commerce |
| Task | Customer-support response generation |
| Base model | `Qwen/Qwen2.5-3B-Instruct` |
| Fine-tuning | QLoRA with 4-bit quantization |
| Dataset | `bitext/Bitext-retail-ecommerce-llm-chatbot-training-dataset` |
| Dataset licence | CDLA-Sharing-1.0 |
| Training environment | Google Colab GPU |
| Demo interface | Gradio |

The source dataset contains 44,884 retail e-commerce conversations across 46 intents. The notebook removes seven intents that require live catalogue or store information, then filters unsafe, duplicated, broken, placeholder-heavy, and unsuitable responses.

## 🔧 Method

1. Load and inspect the retail e-commerce dataset.
2. Clean the questions and responses and record why rows are removed.
3. Deduplicate normalized questions and answers before splitting.
4. Create deterministic train, validation, and untouched test sets.
5. Reject exact and high-similarity questions across split boundaries.
6. Fine-tune Qwen with prompt-completion data and assistant-response-only loss.
7. Select the saved checkpoint using validation loss.
8. Compare the base and fine-tuned models on held-out test questions.
9. Save the adapter, tokenizer, settings, split manifest, metrics, and answers in Google Drive.
10. Load the saved adapter and launch the Gradio chatbot.

## ✅ Data Audit

The current data-only audit produced:

| Check | Result |
| --- | ---: |
| Raw rows | 44,884 |
| Clean support rows | 10,886 |
| Supported intents | 39 |
| Training rows | 2,500 |
| Validation rows | 195 |
| Test rows | 195 |
| Exact question overlap | 0 |
| Exact answer overlap | 0 |
| Highest cross-split similarity | 0.7955 |
| Rejection threshold | 0.80 |

The notebook repeats these checks during execution and stops if the conditions are not met.

## 💾 Saved Model Workflow

The full training path is required only when a matching reviewed adapter is not already available. Checkpoints and the LoRA adapter are saved to Google Drive. A later Colab session downloads the public base Qwen model, loads the saved adapter from Drive, and runs inference without repeating fine-tuning.

The notebook also stores a run signature and split hashes. This prevents an adapter trained with different settings or data splits from being silently reused.

## 📊 Evaluation

Validation loss is used during training for checkpoint selection. The held-out test set is not passed to the trainer. After training, the notebook compares base and fine-tuned responses on 54 test questions and records:

- ROUGE-L against the cleaned reference response
- copied-question rate
- unsafe or invented contact-detail rate
- broken-text rate
- empty-answer rate

The comparison CSV and JSON summary are created only after the evaluation cells run successfully.

## ⚠️ Limitations

- The dataset is synthetic and cannot represent every real customer conversation.
- The bot has no access to orders, couriers, payment gateways, refunds, or customer accounts.
- It cannot confirm live status, prices, stock, policies, or delivery estimates.
- ROUGE-L measures text overlap and does not fully measure factual usefulness.
- A human should review difficult, sensitive, or account-specific cases.

## 📁 Repository Contents

```text
.
├── Retail E-commerce_Qwen25_3B_QLoRA_Customer_Support_Bot.ipynb
├── assets/
│   └── industrygpt-chatbot-banner.webp
└── README.md
```

## ▶️ Runtime Status

The notebook source and data methodology have been checked locally. A fresh Google Colab GPU run is still required after these methodology changes to create the reviewed adapter and updated evaluation files. Saved notebook output is not treated as proof of a new end-to-end run.

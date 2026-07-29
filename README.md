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
| Dataset | `bitext/Bitext-customer-support-llm-chatbot-training-dataset` |
| Training environment | Google Colab GPU |
| Demo interface | Gradio |

The source dataset contains 26,872 customer-support conversations across 11 categories and 27 intents. The notebook cleans unsafe, broken, overly long, overly short, and unsuitable responses before preparing the training data.

## 🔧 Method

1. Load and inspect the Bitext customer-support dataset.
2. Clean the questions and responses and record why rows are removed.
3. Sample the training data across all 27 intents so that one intent does not dominate the run.
4. Exclude exact training pairs before selecting the evaluation subset.
5. Convert each question and response into Qwen's chat format.
6. Load Qwen in 4-bit mode and attach trainable LoRA layers.
7. Fine-tune for one epoch and save checkpoints directly to Google Drive.
8. Save the final adapter and tokenizer separately from the base model.
9. Compare base and fine-tuned answers on 54 common support questions.
10. Reload the saved adapter and launch the Gradio chatbot.

## ✅ Data Audit

The current data-only audit produced:

| Check | Result |
| --- | ---: |
| Raw rows | 26,872 |
| Clean rows | 25,075 |
| Removed rows | 1,797 |
| Categories | 11 |
| Intents | 27 |
| Training rows | 2,484 |
| Evaluation rows | 100 |
| Epochs | 1 |

The cleaning summary and sample rows are saved in Google Drive for later review.

## 💾 Saved Model Workflow

The full base Qwen model is downloaded from Hugging Face when a Colab session starts. Only the trained LoRA adapter, tokenizer, settings, and checkpoints are stored in Google Drive. If the adapter files already exist, the notebook skips training and loads the saved adapter for inference.

## 📊 Evaluation

The saved training output records 621 training steps over one epoch with a training loss of approximately `0.5601`. A separate 100-row subset is supplied to the trainer for periodic evaluation.

The notebook also generates base-model and fine-tuned answers for 54 common customer-support questions. This is a qualitative comparison covering damaged products, refunds, delivery, payments, account access, cancellation, returns, exchanges, invoices, complaints, and subscriptions. The completed answers and run settings are saved as CSV and JSON files in Google Drive.

## ⚠️ Limitations

- The dataset is synthetic and cannot represent every real customer conversation.
- Training uses a capped sample because of Colab GPU and runtime limits.
- The evaluation subset excludes exact training pairs, but the notebook does not perform group-based or semantic-duplicate splitting.
- The 54 demo questions provide a practical qualitative check, not a fully independent benchmark.
- The bot has no access to orders, couriers, payment gateways, refunds, or customer accounts.
- It cannot confirm live status, prices, stock, policies, or delivery estimates.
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

The LoRA adapter is saved in Google Drive and has been loaded successfully in a later Colab session. The notebook generated a customer-support response, completed the 54-question base-versus-fine-tuned comparison, saved the evaluation files, and launched the chatbot without repeating training. Exact working library versions are listed in Code Cell 01 for future sessions.

For a fresh Colab runtime, run Code Cell 01 first. The cell now stops immediately if installation fails and verifies every required package version before reporting success. Restart the Colab session once, then run Code Cells 02, 03, 12, 13, and 16 to load the saved adapter and open the chatbot. Training is not repeated.

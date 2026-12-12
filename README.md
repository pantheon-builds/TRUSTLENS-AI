# TRUSTLENS AI

**AI-powered job and internship fraud awareness project**

Live project: https://trustlens-ai.adaptionlabs.app/

TRUSTLENS AI was developed for AI BuildFest Problem Statement 01, focused on identifying potentially fraudulent job and internship opportunities. The project explores using an AI model trained through the AdaptionLabs AI platform and presenting the project through a web interface.

## Problem

Students and job seekers may encounter suspicious recruitment posts, including misleading salary claims, requests for upfront payments, impersonated companies, and questionable recruiter communication. It can be difficult to assess these warning signs quickly.

## Project goal

The goal of TRUSTLENS AI is to help users examine recruitment-related information and become more aware of possible fraud indicators before proceeding with an opportunity.

## Model-training details

The training configuration shared for this project records:

- Base model: `openai/gpt-oss-20b`
- Fine-tuning method: Supervised Fine-Tuning (SFT)
- Fine-tuning type: LoRA
- Training data format: chat
- Epochs: 3
- Learning rate: 0.0002
- LoRA rank: 32
- LoRA alpha: 64
- LoRA dropout: 0.05

See [`model/model_training_config.json`](model/model_training_config.json).

## Dataset

The AdaptionLabs dataset used in the project was identified as `india_job_fraud_dataset` and described in the platform as synthetic Indian job postings labelled as legitimate or fraudulent.

The exact original public source or download URL has not yet been independently confirmed. See [`dataset/README.md`](dataset/README.md).

## Project website

Visit: https://trustlens-ai.adaptionlabs.app/

## Repository contents and limitations

This repository currently contains project documentation and the training configuration supplied by the project team. It does **not** contain the website's frontend/backend source code, trained model weights, an inference API implementation, or evaluation results.

Do not interpret this repository as the complete application source code. Add the actual application source files and any permitted deployment instructions before presenting it as the full source-code repository.

## Responsible-use note

TRUSTLENS AI should be treated as an awareness and screening aid, not as a guarantee that a job is genuine or fraudulent. Users should independently verify employers and recruitment communications through official channels.

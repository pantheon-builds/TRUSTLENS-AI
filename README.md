# TRUSTLENS AI 🔍
### AI-Powered Job & Internship Fraud Detection

TRUSTLENS AI is an AI-based project developed for **AI BuildFest – Problem Statement 01**. Its goal is to help students, freshers, and job seekers identify potentially fraudulent job and internship opportunities.

🌐 **Live Website:** https://trustlens-ai.adaptionlabs.app/

---

## 🎯 Problem Statement

Online recruitment platforms can expose job seekers to fake job postings, misleading salary offers, impersonated companies, suspicious recruiters, and fraudulent payment requests.

TRUSTLENS AI explores how Artificial Intelligence can help identify suspicious recruitment patterns and improve awareness of job-related scams.

## 💡 Project Overview

TRUSTLENS AI combines model fine-tuning through the AdaptionLabs AI platform with a web-based interface designed around job and internship fraud detection.

The project uses a dataset named `india_job_fraud_dataset`, described on the platform as synthetic Indian job postings labelled as legitimate or fraudulent.

## 🧠 Model Training

The model training configuration includes:

- **Base Model:** `openai/gpt-oss-20b`
- **Trained Model Identifier:** `adaption_india_job_scam_dataset`
- **Training Method:** Supervised Fine-Tuning (SFT)
- **Fine-Tuning Technique:** LoRA
- **Epochs:** 3
- **Learning Rate:** 0.0002
- **LoRA Rank:** 32
- **LoRA Alpha:** 64

Model training was carried out using the AdaptionLabs AI platform.

## 🛠️ Technology & Tools

- AdaptionLabs AI
- GPT-OSS-20B
- Supervised Fine-Tuning (SFT)
- LoRA Fine-Tuning
- AI/ML
- Web Interface

## 🌐 Live Project

Explore the project here:

**https://trustlens-ai.adaptionlabs.app/**

## 🎓 Built For

**AI BuildFest – Problem Statement 01**

Project Name: TRUSTLENS AI

## ⚠️ Project Status & Limitations

This repository currently contains project documentation and model training configuration details. It does not contain the complete website source code, model weights, or a verified inference API implementation.

Model performance metrics and accuracy have not been published here.

## 🚀 Vision

To make online job searching safer by helping students and job seekers become more aware of recruitment fraud through AI-powered analysis.

---

**TRUSTLENS AI | Building Trust in Every Opportunity.**

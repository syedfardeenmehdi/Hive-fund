# HiveFund — AI-Powered Crowdfunding Platform

> A crowdfunding platform that combines machine learning, secure payments,
> and blockchain technology to improve trust and transparency in online fundraising.

## 🚀 Live Demo

[Live Demo](https://hive-fund.vercel.app/)

## 📂 Source Code

[GitHub Repository](https://github.com/syedfardeenmehdi/Hive-fund)

---

## 🎯 Problem

Online crowdfunding platforms face a major trust problem.

Donors often have limited information about whether a campaign is legitimate,
while platform administrators have to manually review large numbers of campaigns.

HiveFund was built to explore how AI-assisted verification and transparent
transaction records could make crowdfunding safer.

---

## 💡 Solution

HiveFund introduces an AI-assisted verification layer that analyzes campaign
information and generates risk/trust signals before a campaign is approved.

The platform combines:

- Machine Learning
- Natural Language Processing
- React
- Node.js / Express
- MongoDB
- Razorpay
- Solidity / Smart Contracts

---

## ✨ Key Features

### AI Campaign Verification

Analyzes campaign information to identify potentially suspicious campaigns.

### Trust Scoring

Generates a trust/risk score based on campaign-related information.

### Fraud Detection

Machine-learning models identify patterns associated with potentially fraudulent activity.

### Admin Review

AI results are presented to administrators who make the final approval decision.

### Secure Payments

Razorpay integration enables online donations.

### Blockchain Layer

Smart-contract components are included as part of the project's blockchain architecture
for exploring transparent transaction recording.

---

## 🏗️ Architecture

```text
                    React Frontend
                          │
                          ▼
                 Node.js / Express API
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
           MongoDB     Python ML    Razorpay
                          │
                          ▼
                   Trust/Fraud Score
                          │
                          ▼
                    Smart Contracts


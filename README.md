# 🌾 FarmSight – AI-Powered Smart Agriculture Copilot

**FarmSight** is an AI-powered multilingual agricultural decision-support platform designed to help farmers make informed decisions about crop health, weather conditions, irrigation, and market opportunities.

Developed for **DECODE SIH 2026 – Bharat Shakti | PS2: Smart Agriculture Copilot**, FarmSight focuses on three crops: **Paddy, Groundnut, and Cotton**.

Our goal is to go beyond basic disease detection by combining crop intelligence, contextual farm information, risk analysis, and What-If simulation into a unified decision-support system.

## 🎯 Problem Statement

Farmers often depend on separate tools for crop disease identification, weather updates, irrigation guidance, and market prices. These disconnected sources make it difficult to understand the overall condition of a farm and choose the right action at the right time.

FarmSight aims to bring these insights together in one platform and provide understandable, context-aware recommendations.

## 💡 Our Solution

FarmSight follows a decision-support workflow:

**SENSE → DETECT → EXPLAIN → PREDICT → SIMULATE → RECOMMEND → LEARN**

The platform combines crop-specific disease detection, weather information, farm context, explainable risk analysis, and scenario simulation to support agricultural decision-making.

## ✨ Key Features

### 1. Crop Disease Intelligence
- AI-based leaf disease identification.
- Crop-specific classification for Paddy, Groundnut, and Cotton.
- Prediction confidence to help communicate model uncertainty.
- Disease explanations and management guidance.

### 2. Farm Digital Twin
- Maintains a structured digital representation of a farmer's field.
- Combines crop details, growth stage, soil condition, weather, disease observations, and farm history.
- Provides a unified context for risk analysis and simulation.

### 3. Weather-Aware Risk Analysis
- Integrates weather information such as temperature, humidity, and rainfall.
- Uses contextual farm information and research-backed rules.
- Estimates relevant crop-health and water-stress risks.

### 4. What-If Simulator
Allows farmers to compare possible actions, such as:
- Irrigate Now
- Wait 12 Hours
- Wait 24 Hours

The system evaluates each scenario using the risk engine and displays comparative risk scores, changes, and the rules influencing the results.

### 5. Explainable Agricultural Recommendations
- Uses trusted agricultural information to support explanations.
- Explains why a condition may occur and how it can be managed.
- Presents understandable reasons and supporting sources.

### 6. MarketSense
A secondary module that helps farmers compare market opportunities using:
- Current/recent mandi prices.
- Farmer location and crop quantity.
- Estimated transportation costs.
- Estimated net-return comparisons.

### 7. Multilingual and Voice Accessibility
- Designed to support farmer-friendly multilingual interaction.
- Integrates speech-to-text and text-to-speech capabilities.
- Aims to make agricultural information more accessible.

## 🔄 System Workflow

1. Farmer creates or selects a farm profile.
2. Provides crop details, growth stage, soil observations, and location.
3. Weather information is retrieved through a weather API.
4. Farm Digital Twin combines the available farm information.
5. Farmer uploads a crop-leaf image.
6. The crop-specific AI model predicts the likely disease or condition.
7. Disease Intelligence uses farm context and agricultural knowledge to explain the result.
8. The Risk Engine calculates contextual risk scores.
9. What-If Simulator compares alternative farming actions.
10. Decision Engine ranks the evaluated scenarios.
11. The explanation layer presents the recommendation in farmer-friendly language.
12. Farm observations and feedback can be stored for future reference.

**MarketSense Workflow:**

Crop + Quantity + Location → Mandi Price Retrieval → Market Comparison → Transport Cost Estimation → Estimated Net Return.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| AI/ML | PyTorch, MobileNetV3 / EfficientNet-B0 |
| Image Processing | OpenCV |
| Database | PostgreSQL |
| Weather | Open-Meteo, OpenWeather |
| Location | Browser Geolocation API |
| RAG / Retrieval | Tavily |
| LLM | Google Gemini / Lyzr |
| Voice | Google Cloud Speech-to-Text and Text-to-Speech |
| Market Data | data.gov.in / AGMARKNET |
| Deployment | Render |

## 🏗️ High-Level Architecture

```text
             FARMER
                |
        Farm Profile & Location
                |
          Weather API
                |
        FARM DIGITAL TWIN
                |
        Crop Leaf Image
                |
        DISEASE DETECTION
                |
       DISEASE INTELLIGENCE
          /           \
       WHY             HOW
          \           /
           RISK ENGINE
                |
        WHAT-IF SIMULATOR
                |
        DECISION ENGINE
                |
       RAG + LLM EXPLANATION
                |
       MULTILINGUAL OUTPUT
                |
        FARMER RECOMMENDATION
                |
           FEEDBACK
                |
           FARM HISTORY
```

## 🌱 Target Crops

- Paddy
- Groundnut
- Cotton

## 👥 Team – Tech Avengers

Developed as a team project for DECODE SIH 2026.

- Thamaraiselvi M
- Nithila M
- Velvizhi V
- Janani B
- Srimathi T
- Devatharshini S

## 🏆 Hackathon

**Event:** DECODE SIH 2026 – Bengaluru Grand Finale  
**Organizer:** OSCode  
**Track:** Bharat Shakti  
**Problem Statement:** PS2 – Smart Agriculture Copilot  
**Recognition:** Render Track Winner – $600 Render Credits

## 🚀 Project Vision

FarmSight aims to make agricultural decision support more accessible, contextual, explainable, and practical.

By connecting crop intelligence with weather-aware risk analysis and What-If simulation, we aim to help farmers understand not only what is happening in their fields, but also compare possible actions before making decisions.

**FarmSight – Detect. Understand. Simulate. Decide.**

---

*Note: This repository README should be updated to reflect the features and setup instructions actually implemented in the current codebase. Features still under development should be clearly identified as planned or in progress.*

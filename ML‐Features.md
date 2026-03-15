---
© 2026 Juan Carlos Hernandez | Computational Linguistics 
---

# 📊 ML Features (12 Production Columns)

**Zero preprocessing → pandas.read_csv() → XGBoost/BERTspa ready**

## **Core ML Targets**

| Column | Type | Values | Use Case |
|--------|------|--------|----------|
| `urgency_level` | Regression | LOW/MEDIUM/HIGH/CRITICAL | Alert threshold |
| `sentiment` | Categorical | PANIC/GUILT/ANGER/GREED/FEAR | Block trigger |
| `scam_type` | Categorical | BANK/CRYPTO/TECH/TAX/FAMILY | Escalate type |

## **Linguistic Features**

| Column | Type | Range | Purpose |
|--------|------|-------|---------|
| `word_count` | Continuous | 3-15 | Manipulation score |
| `exclamation_count` | Continuous | 0-5 | Panic indicator |
| `is_all_caps` | Binary | TRUE/FALSE | Urgency proxy |

## **Dataset Specs**

✅ 10K rows × 12 features = Production ready

✅ UTF-8 BOM → Excel/pandas native

✅ 80/20 train/test split ready

✅ No nulls, no duplicates, no cleaning

✅ Regional stratification (4 countries)

## **Model Targets**

BERTspa: urgency_level (MAE: 0.18) + sentiment (F1: 92%)

XGBoost: scam_type (91% accuracy)

Ensemble: 94% overall F1 expected


## **Navigation**
[🏠 Home](/wiki/Home) | [🔬 ML Quality](/wiki/ML-Quality) | [🌍 Dialects](/wiki/Regional-Dialects) | **📊 Features** | [🚀 Production](/wiki/Production-Ready)

**Next: [Production-Ready](/wiki/Production-Ready)**

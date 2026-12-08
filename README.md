# Deep Learning in Cybersecurity (DLC) — Course Repository

Репозиторий для практических заданий (Assignments 1–4) и сквозного исследовательского проекта по курсу **Deep Learning in Cybersecurity** (Astana IT University, 2026–2027).

## Структура проекта

```text
dl-in-cybersec/
├── assignments/
│   ├── assignment_1_mlp_ids/              # Week 2: CIC-IDS2017, leakage-free splits, MLP vs baselines
│   ├── assignment_2_cnn_lstm/             # Week 4: PhiUSIIL (CNN) + Loghub HDFS_v1 (LSTM/GRU)
│   ├── assignment_3_ae_transformer_xai/   # Week 7: Autoencoder + Transformer, XAI, calibration
│   └── assignment_4_robustness_deploy/    # Week 9: Robustness, mitigation, monitoring, Model Card
├── project/
│   ├── notebooks/                         # EDA, эксперименты (3+ random seeds, ablation)
│   ├── src/                               # Переиспользуемый код (датасеты, модели, метрики)
│   ├── reports/                           # Related-work matrix (6–10 статей), отчёт (6–10 стр.), слайды
│   ├── MODEL_CARD.md                      # Шаблон Model Card
│   └── CONTRIBUTION_STATEMENT.md          # Шаблон Individual Contribution Statement
├── data/
│   ├── raw/                               # Исходные датасеты (не коммитятся в Git)
│   └── processed/                         # Подготовленные сплиты train/val/test (не коммитятся)
├── requirements.txt
└── .gitignore
```

## Обязательные требования курса
- **Отсутствие data leakage:** независимые `train / val / test` сплиты.
- **Бейзлайны:** сравнение каждой нейросети с классической моделью на тех же сплитах.
- **Метрики:** `PR-AUC`, `F1`, `precision`, `recall`, `FPR` + время/ресурсы + error analysis.
- **Проект:** минимум 3 random seeds, 1 ablation study, threat model + robustness/distribution-shift evaluation.
- **Защита:** строго на английском языке; каждый участник защищает свой вклад.

## Быстрый старт (локально на CPU)

Рекомендуется использовать **Python 3.11 или 3.12** (для стабильной совместимости с PyTorch):

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

Запуск Jupyter:

```bash
jupyter notebook
```

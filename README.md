# Практика 2. Codestyle, форматирование, линтеры

Учебный проект по дисциплине «Управление конфигурацией ПО». Модель по данным переписи
предсказывает, превышает ли годовой доход человека 50 тысяч долларов.

За основу взят учебный кейс из репозитория преподавателя
[develop_ml_course](https://github.com/amalrik1/develop_ml_course/tree/main/sprint2/flask).

Код перенесён из [практики 1](https://github.com/olimov-manu/politech-config-practice-1).

## Ход работы

- [PR #1](../../pull/1): настройка линтеров, CI и форматирование кода;
- [аудит кода](docs/codestyle-audit.md);
- [запуски CI](../../actions).

Проверки локально: `pip install -r requirements-dev.txt`, затем команды из аудита.

## Данные

`data/raw/adults.csv` - датасет [Adult](https://www.kaggle.com/datasets/wenruliu/adult-income-dataset):
48 842 строки, 14 признаков и целевая колонка `class`.

## Состав

- `notebooks/adult_model.ipynb` - исходный ноутбук кейса (вывод ячеек очищен);
- `adult_model.py` - тот же расчёт в виде скрипта.

## Запуск

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux, macOS
pip install -r requirements.txt
python adult_model.py
```

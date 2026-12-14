# Выявление отказного состояния оборудования по технологическим параметрам (AI4I 2020)

## Описание задачи
Проект решает задачу бинарной классификации текущего отказного состояния оборудования (`Machine failure`) по технологическим параметрам работы и износу инструмента на основе датасета AI4I 2020 Predictive Maintenance Dataset (UCI Machine Learning Repository, dataset 601).

## Зачем нужен проект
По параметрам работы оборудования и износу инструмента определяется, находится ли станок в отказном состоянии (`Machine failure`: `0` - норма, `1` - отказ). Это помогает оперативно заметить проблему на участке и принять решение о проверке или остановке оборудования.

## Данные
- Источник: UCI AI4I 2020 Predictive Maintenance Dataset (`ai4i2020.csv`, 10 000 наблюдений, синтетические данные) https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset
- Положите файл `ai4i2020.csv` в ту же папку, где находится `project.ipynb`.
- Столбцы `UDI`, `Product ID` и флаги отдельных отказов (`TWF`, `HDF`, `PWF`, `OSF`, `RNF`) при обучении не используются.

## Состав проекта
- `project.ipynb` - ноутбук с проверкой данных, графиками, обучением модели, проверкой метрик и примером запуска.
- `rf_maintenance_model.joblib` - сохранённая обученная модель вместе с предобработкой признаков. При повторном запуске `project.ipynb` файл перезаписывается тем же способом (`random_state=42`).
- `README.md` - описание проекта, данных и инструкции по запуску.
- `requirements.txt` - список библиотек для запуска.

## Установка зависимостей и запуск
- Использовался Python 3.10.0 (`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `joblib`).

- Установка зависимостей:
pip install -r requirements.txt

- Запуск ноутбука целиком из терминала: 
jupyter nbconvert --to notebook --execute --inplace project.ipynb

## Источники
- Страница датасета AI4I 2020 Predictive Maintenance Dataset https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset
- Предобработка разнотипных признаков (ColumnTransformer) https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html
- Описание набора данных Machine Predictive Maintenance Classification https://www.kaggle.com/datasets/shivamb/machine-predictive-maintenance-classification
- Инструменты и библиотеки: Python 3.10.0, Jupyter Notebook, библиотеки из `requirements.txt` (`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `joblib`)


# I’m Something of a Painter Myself — Kaggle Solution

Решение для соревнования [Kaggle: I’m Something of a Painter Myself](https://www.kaggle.com/competitions/ime-something-of-a-painter-myself).

## 📌 Описание
В этом проекте реализована модель компьютерного зрения, которая классифицирует изображения картин по заданным категориям.  
В качестве основы использовалась предобученная нейросеть (transfer learning), дообученная на датасете соревнования.



## ⚙️ Используемые технологии
- Python 3.10+
- PyTorch / torchvision
- Pandas, NumPy
- scikit-learn
- Albumentations
- tqdm

## 🚀 Запуск проекта
1. Клонировать репозиторий:
```bash
git clone https://github.com/username/painter-myself.git
cd painter-myself

	2.	Установить зависимости:

pip install -r requirements.txt

	3.	Скачать данные с Kaggle и положить в папку data/.
	4.	Запустить обучение:

python src/train.py

	5.	Сгенерировать предсказания:

python src/inference.py



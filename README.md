# ML Iris Service (Docker)

Простой ML-сервис на FastAPI, обученный на датасете Iris.

## Описание проекта

В проекте обучается модель Logistic Regression на датасете Iris из библиотеки scikit-learn.  
После обучения модель сохраняется в файл `model.pkl`, а FastAPI сервис использует её для предсказаний.

## Структура проекта

ml-app-docker/
app/main.py — FastAPI сервис  
train_model.py — обучение модели  
model/model.pkl — сохранённая модель  
requirements.txt — зависимости  
Dockerfile — сборка контейнера  
docker-compose.yml — запуск через compose  

## Обучение модели

Перед запуском контейнера необходимо обучить модель:

python train_model.py

После выполнения появится файл:

model/model.pkl

## Сборка Docker образа

docker build -t ml-app:1.0 .

## Запуск контейнера

docker run -p 8000:8000 ml-app:1.0

Сервис будет доступен по адресу:

http://localhost:8000

## Swagger документация

http://localhost:8000/docs

## Пример запроса

curl -X POST "http://localhost:8000/predict" \
-H "Content-Type: application/json" \
-d '{
"sepal_length":5.1,
"sepal_width":3.5,
"petal_length":1.4,
"petal_width":0.2
}'

Ответ:

{"prediction":0}

## Запуск через docker-compose

docker-compose up --build

Остановка:

docker-compose down


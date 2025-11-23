# Домашнее задание №4
## Разные виды дистилляции
### В ходе домашнего задания испытаны разные виды дистилляции и их комбинации.

Решается задача классификации изображений на датасете Cifar-10.

За основы были взяты такие архитектуры Учителя и Ученика
Учитель:
- Conv2d(3, 128, kernel_size=3, padding=1)
- ReLU
- Conv2d(128, 64, kernel_size=3, padding=1)
- ReLU
- MaxPool2d(kernel_size=2, stride=2)
- Conv2d(64, 64, kernel_size=3, padding=1)
- ReLU
- Conv2d(64, 32, kernel_size=3, padding=1)
- ReLU
- MaxPool2d(kernel_size=2, stride=2)
- Linear(2048, 512)
- ReLU
- Dropout(0.1),
- Linear(512, 10)

Студент:
- Conv2d(3, 16, kernel_size=3, padding=1)
- ReLU()
- MaxPool2d(kernel_size=2, stride=2)
- Linear(1024, 256),
- ReLU(),
- Dropout(0.1),
- Linear(256, num_classes)
- Conv2d(16, 16, kernel_size=3, padding=1)
- ReLU(),
- MaxPool2d(kernel_size=2, stride=2)
- nn.Linear(512, 10)

### Эксперимент 1
Студент обучается на основе собственных предсказаний и выходах учителя:
- Teacher accuracy: 75.12%
- Student accuracy without teacher: 71.26%
- Student accuracy with CE + KD: 71.10%

### Эксперимент 2
Студент обучается на основе собственных предсказаний и выходе бэкбоуна (косинусное расстояние между скрытыми представлениями):
- Student accuracy with CE + Cosine : 72.16%

### Эксперимент 3
Студент обучается на основе собственных предсказаний и скрытого слоя учителя, а также обучает собственный слой, на основе выхода бэкбоуна учителя (MSE лосс):
- Student accuracy with CE + MSE: 71.39%

### Эксперимент 4 (бонусный)
Similarity-Preserving (SP) Distillation. Студент учится понимать связи между картинками так же, как Учитель.Если для Учителя картинка А похожа на картинку Б (их скалярное произведение велико), то и для Студента они должны быть похожи. Мы выравниваем не сами признаки, а матрицы сходства (Similarity Matrices) внутри батча:
SP Teacher Accuracy: 75.67%
SP Student Accuracy: 64.56%

Данный метод оказался хуже предыдущих в моей реализации.

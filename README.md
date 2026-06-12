# Accidental-Recognition

OMR-модуль распознавания знаков альтерации нотного текста на основе ResNet18.

## О проекте

Классификация музыкальных символов альтерации (♭ ♯ ♮ + reject) на датасете Choi Accidentals (2955 изображений, 4 класса).

Метод: Transfer Learning (ResNet18, ImageNet → fine-tuning layer4).
Результат: 98.48% accuracy на честном page-level split (GroupKFold).

## Датасет

Choi Accidentals — IntuiDoc (IRISA/INRIA, Франция)
https://www-intuidoc.irisa.fr/en/choi\_accidentals/

## Запуск

```
pip install -r requirements.txt
```

Открыть `Accidentals\_somatum.ipynb` в Google Colab.

## Структура

* `choi\_accidentals\_baseline.ipynb` — основной ноутбук
* `presentation/` — презентация для защиты


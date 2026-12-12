# Lab 6 - TruFor

Запуск та розбір коду з наукової статті [TruFor (CVPR 2023)](https://arxiv.org/abs/2212.10957v3) на базі оригінального репозиторію [grip-unina/TruFor](https://github.com/grip-unina/TruFor).

## Як запустити

1. Клонуйте `https://github.com/grip-unina/TruFor` поруч із цією папкою та встановіть бібліотеки з `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```
2. Завантажте ваги `TruFor_weights.zip` з репозиторію авторів і розпакуйте `trufor.pth.tar` у `../TruFor/test_docker/weights/trufor.pth.tar` (самі ваги в репозиторій не додані).
3. Для роботи на сучасному PyTorch і Windows у `TruFor/test_docker/src/trufor_test.py` треба передати `weights_only=False` у `torch.load` і поправити перевірку сліша в `sub_path`.
4. Відкрийте `lab6.ipynb`.

## Візуалізація запуску демо

Окрім чотирьох контрольних зображень з репозиторію авторів у папці `images/` додано власну перевірку на фото автомобіля з Wikimedia Commons (`car_original.jpg`) та його локально відредагованій копії із заміною переднього диска (`car_edited.jpg`).

![Результати демо TruFor](results/demo_official.png)

![Додаткова перевірка на фото автомобіля](results/demo_car.png)

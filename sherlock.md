<img width="868" height="634" alt="image" src="https://github.com/user-attachments/assets/9640e9d2-347d-4a55-9b09-96abde706493" /># Sherlock

Sherlock — це консольна утиліта на Python, яка перевіряє величезну кількість сайтів соціальних мереж на наявність користувача із заданим ім'ям (нікнеймом). 
Знайти профіль родича, друга чи колеги в соцмережах за реальним ім'ям та прізвищем вдається далеко не завжди, оскільки багато користувачів воліють приховувати свої особисті дані під псевдонімами.


## Пошук нікнеймів за допомогою Sherlock

### 1. Пошук із виведенням усіх результатів

Вивести список усіх сайтів, на яких нікнейм було знайдено або не знайдено:

```bash
sherlock softserve --print-all
```

*Щоб вивід не був засмічений неуспішними результатами, можна використати команду без прапорця --print-all*
<img width="867" height="666" alt="image" src="https://github.com/user-attachments/assets/21531c30-f754-4255-842d-cca3fdf5f0c9" />
<img width="868" height="634" alt="image" src="https://github.com/user-attachments/assets/f1d12651-f5db-4aa0-8a76-a6eefe5cd6c8" />
<img width="866" height="443" alt="image" src="https://github.com/user-attachments/assets/9992cd69-31a2-43a0-b9c8-2910eb9b5a3f" />


 **Темпоральне рішення:** У разі помилки зв'язку із сервером GitHub ви можете використати параметр `--local`, щоб отримати список сайтів із локальної копії системи:

```bash
 sherlock --local softserve
```

> Зверніть увагу, що локальний файл `data.json` на вашому комп'ютері оновлюється лише разом із оновленням самого пакета Sherlock.

### 2. Збереження результатів у текстовий файл
Запустити пошук нікнейму по понад 300 сайтах та зберегти результат у текстовий файл
```bash
sherlock softserve -o ~/result.txt
```
<img width="804" height="665" alt="image" src="https://github.com/user-attachments/assets/0e6147db-3ae8-40c5-b287-e130eed2ee3d" />


### 3. Одночасне виведення в консоль та файл

Щоб бачити хід сканування в консолі й одночасно записувати результати у файл:

```bash
sherlock softserve -o ~/result.txt --print-all
```

### 4. Експорт результатів у формат CSV

Ви можете зберегти звіт у табличному форматі `csv` за допомогою команди:

```bash
sherlock softserve --csv
```

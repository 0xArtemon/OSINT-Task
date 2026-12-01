# Shodan

Shodan — це пошукова система для підключених до інтернету пристроїв. Уся платформа Shodan (сканування, пошук IP, запити та потокова передача даних) доступна для розробників.

---

## Початок роботи

Перед початком використання інструменту вам необхідно зареєструватися на вебсайті [Shodan](https://www.shodan.io/) та отримати свій API-ключ (`api_key`).

1. Перейдіть на сайт [https://www.shodan.io/](https://www.shodan.io/).


2. Знайдіть та скопіюйте ваш API-ключ в особистому кабінеті розробника.
3. Ініціалізуйте CLI-утиліту **за допомогою вашого API-ключа**:

```bash
shodan init <api_key>

```
<img width="381" height="45" alt="image" src="https://github.com/user-attachments/assets/9750a2c4-fc6a-4df0-be11-ae3ecaee790a" />

4. Тепер ви можете вивести свою зовнішню IP-адресу:

```bash
shodan myip

```
<img width="348" height="45" alt="image" src="https://github.com/user-attachments/assets/e97e514e-a7a3-4f68-a594-28d629a4aec1" />

---

## Робота із запитами в Shodan

Шукати інформацію можна як через веб-інтерфейс, так і безпосередньо в CLI.

### Базові пошукові запити

Щоб дізнатися загальну кількість результатів для певного запиту:

```bash
shodan count apache

```
<img width="353" height="49" alt="image" src="https://github.com/user-attachments/assets/542db331-6de3-4d04-bfec-55bc2a49d96d" />

### Перевірка лімітів та кредитів API

Щоб перевірити поточний стан кредитів вашого акаунту, виконайте:

```bash
shodan info

```
<img width="346" height="58" alt="image" src="https://github.com/user-attachments/assets/7ce21b1d-d9d8-4ed9-9ca3-89b4c804a9ed" />

### Використання фільтрів

Ви можете шукати специфічні дані всередині HTML-коду домену. Наприклад, щоб знайти сервери у домені `google.com`, які мають слово "Apache" в HTML-коді:

```bash
shodan stats http.html:Apache google.com

```
<img width="864" height="357" alt="image" src="https://github.com/user-attachments/assets/11c659b8-a9ab-43eb-bb84-032519ecccd2" />

> **Підказка:** Повний перелік офіційних пошукових фільтрів можна знайти на [довідковій сторінці фільтрів Shodan](https://www.shodan.io/search/filters).
> 
> 

---

## Приклади аналізу мережі та портів

Ви можете використовувати Shodan для збору інформації про порти, які використовуються пристроями в певній мережі або на конкретному сервері.

1. Спочатку дізнайтеся IP-адресу потрібного сайту (наприклад, `softserveinc.com`):

```bash
ping -c 2 softserveinc.com

```
<img width="861" height="133" alt="image" src="https://github.com/user-attachments/assets/ceaa6f5d-8442-41b1-ac48-ec5a6c674dad" />

2. Отримайте інформацію про порти, що використовуються цим пристроєм (замініть `<ip_address>` на отриманий IP):



```bash
shodan stats --facets port net:<ip_address>

```
<img width="872" height="190" alt="image" src="https://github.com/user-attachments/assets/24aa2e40-89cb-433c-af19-0181f76fcab5" />

3. Отримайте інформацію про порти, що використовуються пристроями в межах усього діапазону підмережі `/24`:



```bash
shodan stats --facets port net:<ip_address>/24

```
<img width="868" height="189" alt="image" src="https://github.com/user-attachments/assets/ba561202-0041-4ca5-95c0-48e991e3a9a5" />

---

## Популярні сценарії використання Shodan

Shodan є надзвичайно ефективним інструментом для моніторингу підключеної інфраструктури. Зазвичай його використовують для пошуку:

* Веб-камер та систем відеоспостереження


* Пристроїв зв'язку VoIP


* Відкритих або незахищених баз даних (наприклад, MongoDB, MySQL)


* Морського та промислового навігаційного обладнання


* Доступних файлів та відкритих директорій


* Застарілих операційних систем Windows, що не мають актуальних оновлень безпеки


* Пристроїв із заводськими або стандартними обліковими даними за замовчуванням



# PoE 2 + Tableau - пет-проект по анализу цен

## Контекст и задача
Собрать данные о ценах на уникальные предметы Path of Exile 2 и построить дашборд для анализа цен, объёмов и динамики за 7 дней.

## Моя роль
Аналитик данных: настройка сбора (Apify), очистка/обработка, визуализация в Tableau.

## Что сделано
- Настроен сбор данных через Apify Actor (`pshivam/path-of-exile-prices-scraper`)
- Подготовлены датасеты и дашборд в Tableau:
  - Цена в хаосах (с разбивкой corrupted true/false)
  - Объём выставленных на продажу предметов
  - Динамика изменения цен за 7 дней (`priceChange7d`)

## Стек
Apify, JSON/CSV, SQL/Python (обработка), Tableau

## Выводы
Полный ETL-пайплайн от сырых данных poe.ninja до визуализации позволяет быстро выделять топ-предметы, аномалии и резкие изменения цен; тонкие листинги требуют аккуратной фильтрации.

## Как посмотреть 
- Скриншоты дашборда: `01_Price_Chaos.png`, `02_Volume_Listings.png`, `03_Price_Change_7d.png`
- Исходник книги: `source/POE2.twb` (требуется Tableau Desktop для открытия) <https://drive.google.com/file/d/1z-iQ9DEKAf1YPzTaAy0Q-xvGswvbZoDi/view?usp=drive_link>
- Описание ETL: `02_ETL_Description.md`


<img width="1280" height="337" alt="01_Price_Chaos" src="https://github.com/user-attachments/assets/944d1da1-cf62-4ae3-b8b3-6039807a35a8" />
<img width="1280" height="352" alt="02_Volume_Listings" src="https://github.com/user-attachments/assets/e1ab51c0-8e14-4d23-ab3c-2535d295c007" />
<img width="1280" height="353" alt="03_Price_Change_7d" src="https://github.com/user-attachments/assets/fc0e4137-38b3-42d1-83db-5ac0222541cc" />


[02_ETL_Description.docx](https://github.com/user-attachments/files/37002514/02_ETL_Description.docx)


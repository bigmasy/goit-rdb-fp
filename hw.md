# Опис фінального проєкту

## 1. Завантажте дані:

### Створіть схему pandemic у базі даних за допомогою SQL-команди.

```sql
create schema pandemic;

```

### Оберіть її як схему за замовчуванням за допомогою SQL-команди.

```sql
use pandemic;

```

### Імпортуйте дані за допомогою Import wizard так, як ви вже робили це у темі 3.

### Продивіться дані, щоб бути у контексті.

```sql
select * from infectious_cases;
```

## 2. Нормалізуйте таблицю infectious_cases до 3ї нормальної форми. Збережіть у цій же схемі дві таблиці з нормалізованими даними.

```sql
USE pandemic;

CREATE TABLE Countries (
    country_id INT AUTO_INCREMENT PRIMARY KEY,
    Entity VARCHAR(255) NOT NULL,
    Code VARCHAR(10) NOT NULL UNIQUE
);

INSERT IGNORE INTO Countries (Entity, Code)
SELECT DISTINCT Entity, Code
FROM infectious_cases;

USE pandemic;

ALTER TABLE infectious_cases
ADD COLUMN country_id INT;

UPDATE infectious_cases AS ic
JOIN Countries AS c ON ic.Entity = c.Entity AND ic.Code = c.Code
SET ic.country_id = c.country_id;

ALTER TABLE infectious_cases
ADD CONSTRAINT fk_country
FOREIGN KEY (country_id)
REFERENCES Countries (country_id);

ALTER TABLE infectious_cases
DROP COLUMN Entity,
DROP COLUMN Code;

ALTER TABLE infectious_cases
RENAME TO Infections_Data;
```

Виконайте запит SELECT COUNT(\*) FROM infectious_cases , щоб ментор міг зрозуміти, скільки записів ви завантажили у базу даних із файла.

## 3. Проаналізуйте дані:

Для кожної унікальної комбінації Entity та Code або їх id порахуйте середнє, мінімальне, максимальне значення та суму для атрибута Number_rabies.
💡 Врахуйте, що атрибут Number_rabies може містити порожні значення ‘’ — вам попередньо необхідно їх відфільтрувати.

Результат відсортуйте за порахованим середнім значенням у порядку спадання.
Оберіть тільки 10 рядків для виведення на екран.

```sql
USE pandemic;

SELECT
    c.Entity AS Country_Name,
    c.Code AS Country_Code,
    COUNT(t1.Number_rabies) AS Total_Records_Counted,

    AVG(CONVERT(t1.Number_rabies, DECIMAL)) AS Avg_rabies,
    MIN(CONVERT(t1.Number_rabies, DECIMAL)) AS Min_rabies,
    MAX(CONVERT(t1.Number_rabies, DECIMAL)) AS Max_rabies,
    SUM(CONVERT(t1.Number_rabies, DECIMAL)) AS Sum_rabies
FROM
    Infections_Data AS t1
JOIN
    Countries AS c ON t1.country_id = c.country_id
WHERE
    t1.Number_rabies IS NOT NULL
    AND t1.Number_rabies <> ''
GROUP BY
    Country_Name, Country_Code
ORDER BY
    Avg_rabies DESC
LIMIT 10;
```

## 4. Побудуйте колонку різниці в роках.

Для оригінальної або нормованої таблиці для колонки Year побудуйте з використанням вбудованих SQL-функцій:

атрибут, що створює дату першого січня відповідного року,
💡 Наприклад, якщо атрибут містить значення ’1996’, то значення нового атрибута має бути ‘1996-01-01’.
атрибут, що дорівнює поточній даті,
атрибут, що дорівнює різниці в роках двох вищезгаданих колонок.
💡 Перераховувати всі інші атрибути, такі як Number_malaria, не потрібно.

👉🏼 Для пошуку необхідних вбудованих функцій вам може знадобитися матеріал до теми 7.

```sql
SELECT
    `Year`,
    STR_TO_DATE(CONCAT(`Year`, '-01-01'), '%Y-%m-%d') AS Date_of_Year,
    CURDATE() AS CurrentDate,

    TIMESTAMPDIFF(
        YEAR,
        STR_TO_DATE(CONCAT(`Year`, '-01-01'), '%Y-%m-%d'),
        CURDATE()
    ) AS Years_Difference
FROM
    Infections_Data
LIMIT 10;
```

## 5. Побудуйте власну функцію.

Створіть і використайте функцію, що будує такий же атрибут, як і в попередньому завданні: функція має приймати на вхід значення року, а повертати різницю в роках між поточною датою та датою, створеною з атрибута року (1996 рік → ‘1996-01-01’).
💡 Якщо ви не виконали попереднє завдання, то можете побудувати іншу функцію — функцію, що рахує кількість захворювань за певний період. Для цього треба поділити кількість захворювань на рік на певне число: 12 — для отримання середньої кількості захворювань на місяць, 4 — на квартал або 2 — на півріччя. Таким чином, функція буде приймати два параметри: кількість захворювань на рік та довільний дільник. Ви також маєте використати її — запустити на даних. Оскільки не всі рядки містять число захворювань, вам необхідно буде відсіяти ті, що не мають чисельного значення (≠ ‘’).

```sql
USE pandemic;

DELIMITER //
CREATE FUNCTION calculate_year_difference(input_year INT)
RETURNS INT
DETERMINISTIC
READS SQL DATA
BEGIN
    DECLARE current_year INT;
    DECLARE years_diff INT;
    SELECT YEAR(CURDATE()) INTO current_year;
    SET years_diff = current_year - input_year;
    RETURN years_diff;
END //
DELIMITER ;

SELECT
    `Year`,
    calculate_year_difference(`Year`) AS Years_Difference_UDF
FROM
    Infections_Data
LIMIT 10;
```

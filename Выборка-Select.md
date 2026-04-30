
### 📐 «Скелет» запроса  

```js
SELECT [DISTINCT] столбцы_или_формулы
FROM таблица
WHERE фильтр_по_строкам
GROUP BY столбцы_группировки
HAVING фильтр_по_группам
ORDER BY сортировка [ASC|DESC]
LIMIT количество [OFFSET пропуск];
```

<details>
<summary> Порядок выполнения (как понимает СУБД) </summary>

1. ```FROM``` → берём таблицу в работу

2. ```WHERE``` → отбрасываем неподходящие строки

3. ```GROUP BY``` → склеиваем строки в группы

4. ```HAVING``` → отбрасываем неподходящие группы

5. ```SELECT``` → вычисляем итоговые столбцы, агрегаты, алиасы

6. ```ORDER BY``` → сортируем готовый результат

7. ```LIMIT``` → обрезаем итоговый список

</details>

### 📦 Готовые примеры

```js
// Выборка всех данных из таблицы
SELECT * FROM book;

// Выборка отдельных столбцов
SELECT title, amount FROM book;

// Простая выборка: фильтр + сортировка + лимит
SELECT title, author, price
FROM books
WHERE price >= 500 AND amount > 0
ORDER BY price DESC
LIMIT 5;

// Группировка + подсчёт статистики + фильтр групп
SELECT author,
       COUNT(*) AS books_count,
       ROUND(AVG(price), 2) AS avg_price,
       SUM(amount) AS total_stock
FROM books
GROUP BY author
HAVING SUM(amount) > 15
ORDER BY avg_price DESC;
// Для каждого автора посчитает количество книг, среднюю цену и общий остаток на складе. 
// Оставит только авторов, у которых на складе >15 книг. Отсортирует по средней цене.
```

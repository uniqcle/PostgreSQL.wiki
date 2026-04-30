```WHERE``` — это фильтр, который отбирает строки до группировки, сортировки и агрегации. Если строка не удовлетворяет условию, она исключается из результата на раннем этапе выполнения запроса. В ```WHERE``` можно использовать только физические столбцы таблицы или индексируемые выражения. Алиасы из ```SELECT``` здесь не работают.

**Базовые операторы сравнения**

Оператор | Описание | Пример
-- | -- | --
```=``` | Равно | ```status = 'active'```
```<>``` или ```!=``` | Не равно | ```price <> 0```
```<```, ```>```, ```<=```, ```>=``` | Сравнение | ```created_at >= '2024-01-01'```
```IS NULL``` / ```IS NOT NULL``` | Проверка на ```NULL``` | phone ```IS NULL```

Никогда не используйте ```= NULL``` или ```<> NULL```! В SQL ```NULL``` означает "неизвестно", поэтому ```NULL = NULL → UNKNOWN```, а не ```TRUE```. Всегда ```IS NULL```.

**1️⃣ Логические операторы**

```js
WHERE status = 'active' AND created_at > NOW() - INTERVAL '30 days'
WHERE role = 'admin' OR role = 'manager'
WHERE NOT (age < 18 OR country = 'RU')
```

**Приоритет**: ```NOT``` → ```AND``` → ```OR```. Всегда используйте скобки для явного порядка:

```js
// ❌ Может отфильтровать не то, что ожидаете
WHERE role = 'admin' OR role = 'manager' AND active = true

// ✅ Явно
WHERE (role = 'admin' OR role = 'manager') AND active = true
```

**2️⃣ ```IN``` и ```NOT IN```**

```js
WHERE city IN ('Москва', 'Санкт-Петербург', 'Казань')
WHERE category_id NOT IN (SELECT id FROM deprecated_categories)
```

**3️⃣ BETWEEN (включительно!)**

```js
WHERE price BETWEEN 100 AND 500  -- эквивалент: price >= 100 AND price <= 500
WHERE created_at BETWEEN '2024-01-01' AND '2024-01-31 23:59:59'
```

💡 Для дат лучше использовать полуинтервал:

```js
WHERE created_at >= '2024-01-01' AND created_at < '2024-02-01' // (избегает проблем с часовыми поясами и 23:59:59).
```
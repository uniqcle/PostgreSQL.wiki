Без ```ORDER BY``` порядок строк в результате не гарантирован. Даже если данные выглядят отсортированными сейчас, после ```VACUUM```, изменения статистики или добавления индекса порядок может измениться. Всегда явно указывайте сортировку, если порядок важен.

```js
SELECT col1, col2, col3
FROM table_name
WHERE condition
ORDER BY 
    col1 [ASC | DESC] [NULLS FIRST | LAST],
    col2 [ASC | DESC] [NULLS FIRST | LAST],
    expression;
```

### 1️⃣ Управление ```NULL``` (критично!)

В PostgreSQL ```NULL``` считается «самым большим» значением по умолчанию:

```js
-- Сначала ненулевые зарплаты по убыванию, затем NULL
SELECT name, salary FROM employees 
ORDER BY salary DESC NULLS FIRST;

-- Сначала активные (status IS NOT NULL), потом отсортированные по дате
SELECT id, status, created_at FROM logs
ORDER BY (status IS NOT NULL) DESC, created_at DESC;
```

### 2️⃣ Сортировка строк и кириллица (COLLATE)

PG сортирует строки согласно локали базы (```lc_collate```). Для русского языка важно явно указать регистронезависимую локаль:

```js
-- Без COLLATE: 'яблоко' может оказаться раньше 'Арбуз'
SELECT name FROM fruits ORDER BY name COLLATE "ru_RU.utf8";

-- Регистронезависимая сортировка (PG 15+)
SELECT name FROM fruits ORDER BY name COLLATE "und-u-ks-level2";
```

> 💡 Проверьте текущую локаль: ```SHOW lc_collate```;

### 3️⃣ Сортировка по выражениям и алиасам

```js
SELECT 
    first_name || ' ' || last_name AS full_name,
    salary * 1.15 AS new_salary
FROM employees
ORDER BY new_salary DESC, full_name COLLATE "ru_RU.utf8";
```

### ⚡ Производительность и оптимизация

Сортировка — одна из самых дорогих операций в SQL. 

**🔍 Как избежать сортировки?**

* Индексы под ```ORDER BY```

Если запрос всегда сортируется по одним столбцам, создайте индекс в том же порядке:

```js
CREATE INDEX idx_orders_date_status ON orders (created_at DESC, status ASC);f
```

* ```LIMIT``` + ```ORDER BY```

При наличии ```LIMIT N``` PG использует оптимизацию "Top-N Heapsort", которая работает быстрее и требует меньше памяти:

```js
SELECT * FROM logs ORDER BY created_at DESC LIMIT 100;
```
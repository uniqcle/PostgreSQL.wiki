## Welcome to the PostgreSQL wiki!

 **Cоздание БД и таблиц**

```js
CREATE DATABASE shop;

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

 **CRUD операции**

```js
-- Insert
INSERT INTO users (name, email) VALUES ('Иван', 'ivan@mail.com');

-- Read
SELECT * FROM users WHERE email LIKE '%mail.com';

-- Update
UPDATE users SET name = 'Иван Петров' WHERE id = 1;

-- Delete
DELETE FROM users WHERE id = 1;
```
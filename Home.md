## Welcome to the PostgreSQL wiki!


Шпаргалка по основным командам

 

```js
// Cоздание БД и таблиц
CREATE DATABASE shop;
DROP DATABASE shop;

// Работа с таблицами
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    created_at TIMESTAMP DEFAULT NOW()
);

ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users DROP COLUMN phone;
TRUNCATE users RESTART IDENTITY;

// Связи (FK)
ALTER TABLE orders ADD CONSTRAINT fk_user 
FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
```
```js
// CRUD операции
// Insert
INSERT INTO users (name, email) VALUES ('Иван', 'ivan@mail.com');

// Read
SELECT * FROM users WHERE email LIKE '%mail.com';

// Update
UPDATE users SET name = 'Иван Петров' WHERE id = 1;

// Delete
DELETE FROM users WHERE id = 1;
```
#### Установка ####
```php
sudo apt-get update

sudo apt-get install postgresql postgresql-contrib

#Во время установки postgres создает нового пользователя (postgres). Дальнейшие команды мы будем выполнять под этим пользователем, для этого нам необходимо зайти под ним
sudo su – postgres

#Для запуска postgres консоли
psql
```

#### Установка из исходных кодов ####
```php
#Необходимые пакеты: GNU Readline, zlib
apt-cache search readline
apt-cache search zlib

apt-get install libreadline-dev

#Скачиваем
wget  https://ftp.postgresql.org/pub/source/v10.0/postgresql-10.0.tar.gz
-- Разархивируем
tar xzf /home/student/postgresql-10.0.tar.gz

#Конфигурируем
cd /home/student/postgresql-10.0/
./configure

#Сборка
Sudo make install
```

#### Пользователь postgres и каталог PGDATA ####
```php
#Создаем каталог data
sudo mkdir /usr/local/pgsql/data

# Назначаем права пользователя postgres
sudo chown postgres /usr/local/pgsql/data

# Входим под пользователем postgres
sudo su  -  postgres
```

#### Создание кластера БД #### 
```php
# Переменные окружения
Export PATH=/usr/local/pgsql/bin:$PATH
export PGDATA=/usr/local/pgsql/data

# вместо PGDATA можн укзывать в параметре -D, тогда при создании кластера пишем initdb -k -D /usr/local/pgsql/data

initdb –k  

export PGDATA=/usr/local/pgsql/data

# вместо PGDATA можн укзывать в параметре -D, тогда при создании кластера пишем initdb -k -D /usr/local/pgsql/data

initdb -k 
```

#### Запуск сервера #### 
```php
# Запускаем кластер. (Не сработал)
postgres$ pg_ctl -w -l /home/postgres/logfile -D /usr/local/pgsql/data start

# Запуск сервера от root
sudo service postgresql start

# Запуск консоли PostgreSQL только от пользователя postgres
psql  
```

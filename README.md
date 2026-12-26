# База данных «Тёплый ряд» (ПМ.11)

БД на SQLite для учёта верхней одежды и оформления заказов, приведена к 3НФ.

**Роли:** Гость смотрит каталог без поиска и фильтров. Клиент входит по логину без пароля, ищет и фильтрует товары, оформляет заказ. Менеджер видит заказы, их состав и сумму, добавляет и удаляет заказы. Администратор дополнительно меняет дату заказа и удаляет позиции.

**Таблицы (11):** `roles`, `users`, `categories`, `subcategories`, `manufacturers`, `compositions`, `sizes`, `products`, `stock_items`, `orders`, `order_items`.

**Файлы:**

* `teplyyryad.db` — база данных SQLite
* `teplyyryad.sql` — SQL-скрипт создания и заполнения БД
* `result.xlsx` — таблицы в Excel
* `erd.pdf` — ER-диаграмма
* `ПиковАК.bak` — резервная копия БД

**Импорт в SQLite:** В DB Browser for SQLite: `File` → `Import` → `Database from SQL file` → выбрать `teplyyryad.sql`.\
Через консоль: `sqlite3 teplyyryad.db < teplyyryad.sql`.\
Резервная копия `ПиковАК.bak` открывается напрямую через `Open Database` (фильтр `*.*`).
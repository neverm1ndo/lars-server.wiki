![lars-logo](https://nmnd.ru/assets/lbg-lars2.png)

***

# Данная версия документации устарела!

Программная документация ПО **LARS** - системы управления игровым сервером **Liberty**.

Система включает в себя серверную и клиентскую части. В данном документе описывается серверная часть **LARS Server**.

# Обзор
- модель REST API для HTTP запросов
- модель WS
- вложенность объектов не более 2x (/logs/search)
- группы пользователей и их привелегии
- Наблюдатель (Watcher)
- парсер логов

# Список сущностей REST API
- [Авторизация и аутентификация: login](https://github.com/neverm1ndo/lars-server/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%B0%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F)
- [Управление списком администрации: admins](https://github.com/neverm1ndo/lars-server/wiki/%D0%A3%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%BC-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%86%D0%B8%D0%B8)
- [Редактирование конфигурационных файлов игрового севера: configs](https://github.com/neverm1ndo/lars-server/wiki/%D0%A0%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D1%85-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D0%B8%D0%B3%D1%80%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-%D1%81%D0%B5%D0%B2%D0%B5%D1%80%D0%B0)
- [Редактирование файлов карт игрового сервера: maps](https://github.com/neverm1ndo/lars-server/wiki/%D0%A0%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D0%BA%D0%B0%D1%80%D1%82-%D0%B8%D0%B3%D1%80%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0)
- [Мониторинг логов игрового сервера: logs](https://github.com/neverm1ndo/lars-server/wiki/%D0%9C%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-%D0%BB%D0%BE%D0%B3%D0%BE%D0%B2-%D0%B8%D0%B3%D1%80%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0)
- [Утилитарные запросы: utils](https://github.com/neverm1ndo/lars-server/wiki/%D0%A3%D1%82%D0%B8%D0%BB%D0%B8%D1%82%D0%B0%D1%80%D0%BD%D1%8B%D0%B5-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B)

Для изменения состояния объекта используются 4 метода:
- **GET** — Получение информации об объекте
- **POST** — Создание нового объекта
- **PUT** — Обновление информации об объекте
- **DELETE** — Удаление объекта

# Наблюдатель и парсер
- [Наблюдатель (Watcher)](https://github.com/neverm1ndo/lars-server/wiki/%D0%9D%D0%B0%D0%B1%D0%BB%D1%8E%D0%B4%D0%B0%D1%82%D0%B5%D0%BB%D1%8C)
- [Парсер (Parser)](https://github.com/neverm1ndo/lars-server/wiki/%D0%9F%D0%B0%D1%80%D1%81%D0%B5%D1%80)

# Сущности WS
- Менеджер клиентов
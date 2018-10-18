# Инструкция по развертыванию проекта

1. Выкачать проект по ссылке https://github.com/soufee/kappers
2. Установить СУБД PostgreSQL + pgAdmin (если не установлено)
3. Скачать и установить в IntellijIDEA plugin lombok. Ссылка для скачивания https://plugins.jetbrains.com/plugin/6317-lombok-plugin
4. Создать БД в postgres и пролить sql скрипты из папки files проекта. В первую очередь проливать скрипт users.sql
5. Открыть проект в IntellijIDEA и в файле application.properties, лежащем в папке resources прописать конфигурации созданной БД
6. Запустить проект, и если не вылезло никаких ошибок, проверять по адресу localhost:8080

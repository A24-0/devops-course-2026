# Мониторинг учебной VM
Ubuntu 24.04, rootful Docker, каталог данных /var/lib/docker. Файлы из ПР №14; версии сохранены.

1. Скопируйте compose.yml, prometheus.yml, datasources.yml в ~/monitoring на VM.
2. Выполните sudo docker compose config -q и проверку promtool из методички.
3. Выполните sudo docker compose up -d. Доступ только через SSH-проброс loopback.
4. Войдите в Grafana admin/admin, смените пароль и импортируйте dashboard.json.
5. После опытов sudo docker compose down (без -v). Тома сохраняются.

JSON содержит пять панелей и запросы, но не измерения. До запуска на VM он является подготовленной конфигурацией дашборда, а не экспортом проверенного стенда.

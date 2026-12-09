# Мониторинг учебной VM — ПР №14
Ubuntu 24.04.5 LTS arm64, Docker 29.1.3, Compose 2.40.3. Файлы соответствуют версиям методички.

1. Скопируйте compose.yml, prometheus.yml, datasources.yml в ~/monitoring на выделенной VM.
2. Выполните sudo docker compose config -q и sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml.
3. Выполните sudo docker compose up -d. Все интерфейсы слушают 127.0.0.1 VM; доступ с хоста через SSH-туннель.
4. При первом входе в Grafana admin/admin смените пароль; импортируйте dashboard.json с источником prometheus-lab.
5. После опытов sudo docker compose down (без -v). Именованные тома сохраняются.

## Проверка 09.12.2026
Три targets UP. Demo ограничен 0.5 CPU и 128m RAM. Во время двухминутной нагрузки наблюдалось 50.00% CPU и 73.35 МиБ RAM; после нагрузки 0% и 6.38 МиБ. Остановка Node Exporter дала up=0, восстановление up=1. После down/up сохранились изменённый пароль, дашборд и историческая точка CPU 50.00046698102463%.

Dashboard.json экспортирован из реально работающей Grafana и содержит пять панелей; история метрик в JSON дашборда не входит. Использована отдельная новая VM вместо недоступной VM прошлых работ.

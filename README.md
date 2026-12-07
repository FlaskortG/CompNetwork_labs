<div align="center">

# Администрирование компьютерных сетей

</div>

| Студент | Группа |
|:---|:---:|
| **Котков Дмитрий** | К3340 |
| **Дидык Глеб** | К3339 |
| **Кондилеев Егор** | К3339 |
| **Голинский Даня** | К3340 |

---

<div align="center">

## Лабораторные работы

### Лабораторная работа №1

</div>

**Материалы:**

- [Файлы лабораторной работы](/lab1)
- [Условие лабораторной работы](/lab1/lab03.pdf)
- [Отчёт лабораторной работы №1](/lab1/ЛР1_Отчет.pdf)

<div align="center">

### Запуск

</div>

Для запуска кластера перейдите в директорию `/lab1`:

```bash
docker compose up -d --build
```

---

<div align="center">

### Лабораторная работа №2

</div>

Мониторинг и логирование Nextcloud с помощью Zabbix, Promtail, Loki и Grafana.

**Материалы**

- [Файлы лабораторной работы](lab2/)
- [Пошаговая настройка и проверка](lab2/README.md)
- [Отчёт лабораторной работы №2](lab2/ЛР2_Отчет.pdf)

**Запуск**

Выполните из корня репозитория.

```bash
cd lab2
docker compose config --quiet
docker compose up -d
docker compose ps
```

| Сервис | Адрес |
| --- | --- |
| Nextcloud | [http://127.0.0.1:8080](http://127.0.0.1:8080) |
| Zabbix | [http://127.0.0.1:8082](http://127.0.0.1:8082) |
| Grafana | [http://127.0.0.1:3000](http://127.0.0.1:3000) |

**Первичная настройка**

1. Создайте администратора Nextcloud и выберите SQLite. Добавьте имя контейнера в доверенные домены командой `docker compose exec -T -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=nextcloud`.
2. В Zabbix импортируйте `template.yml`. Создайте хост `nextcloud` с отображаемым именем `Nextcloud`, группой `Applications` и шаблоном `Test ping template`. Проверьте значение `healthy` в **Monitoring → Latest data**.
3. В Grafana включите плагин Zabbix 4.6.0 и добавьте два источника. URL для Loki — `http://loki:3100`, для Zabbix — `http://zabbix-front:8080/api_jsonrpc.php`.
4. Импортируйте JSON из папки `dashboards`, выбрав Zabbix для панели состояния и Loki для таблицы логов. Если панель состояния показывает «Нет данных», проверьте, что в **Value options → Fields** выбрано **Nextcloud: ping service**.

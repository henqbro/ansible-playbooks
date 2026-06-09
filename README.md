# ansible-playbooks

Коллекция Ansible-плейбуков для автоматизации типовых задач системного администрирования на Linux-серверах (Debian/Ubuntu). Все плейбуки нацелены на группу хостов `my_vms`.

***

## Структура репозитория

```
ansible-playbooks/
├── playbook1_download_extract.yml     # Скачивание и распаковка архива (Apache Kafka)
├── playbook2_tuned.yml                # Установка и настройка tuned
├── playbook3_motd.yml                 # Настройка MOTD (базовый)
├── playbook3_motd_modified.yml        # Настройка MOTD (расширенный)
├── setup_apache.yml                   # Установка Apache через роль
└── roles/
    └── apache_setup/
        ├── tasks/main.yml             # Задачи установки и настройки Apache
        ├── handlers/main.yml          # Обработчик перезапуска Apache
        ├── vars/main.yml              # Переменные роли
        └── templates/
            ├── 000-default.conf.j2    # Jinja2-шаблон VirtualHost конфига
            └── index.html.j2          # Jinja2-шаблон главной страницы
```

***

## Плейбуки

### playbook1_download_extract.yml — Скачивание и распаковка архива

Скачивает дистрибутив **Apache Kafka 3.5.0** (Scala 2.13) с официального зеркала и распаковывает его в `/opt/kafka`.

**Что делает:**
- Создаёт директорию `/opt/kafka` с правами `0755`
- Загружает архив `.tgz` во временный каталог `/tmp`
- Распаковывает архив с опцией `--strip-components=1` (без верхнего уровня каталога)
- Удаляет скачанный архив после распаковки
- Выводит содержимое `/opt/kafka` через `debug`

**Переменные:**

| Переменная | Значение по умолчанию |
|---|---|
| `download_url` | `https://archive.apache.org/dist/kafka/3.5.0/kafka_2.13-3.5.0.tgz` |
| `archive_name` | `kafka.tgz` |
| `extract_path` | `/opt/kafka` |

**Запуск:**
```bash
ansible-playbook playbook1_download_extract.yml
```

***

### playbook2_tuned.yml — Установка и настройка tuned

Устанавливает демон **tuned** для управления профилями производительности системы.

**Что делает:**
- Обновляет кэш пакетов (для Debian/Ubuntu)
- Устанавливает пакет `tuned`
- Запускает сервис и добавляет в автозагрузку (`systemd`)
- Проверяет статус сервиса и выводит активный профиль

**Запуск:**
```bash
ansible-playbook playbook2_tuned.yml
```

***

### playbook3_motd.yml — Настройка MOTD (базовый)

Создаёт информационное приветственное сообщение в `/etc/motd`, которое отображается при входе на сервер.

**Что делает:**
- Создаёт резервную копию текущего `/etc/motd`
- Записывает новый MOTD с использованием фактов Ansible:
  - Имя хоста (`ansible_hostname`)
  - IP-адрес (`ansible_default_ipv4.address`)
  - Дистрибутив и версия ОС
  - Версия ядра
  - Текущая дата и время

**Запуск:**
```bash
ansible-playbook playbook3_motd.yml
```

***

### playbook3_motd_modified.yml — Настройка MOTD (расширенный)

Улучшенная версия предыдущего плейбука с более детальным выводом и перечислением **всех IP-адресов** сервера.

**Дополнительно по сравнению с базовым:**
- Резервная копия сохраняется с меткой времени (epoch) в имени файла
- Выводятся все IPv4-адреса через цикл Jinja2 (`ansible_all_ipv4_addresses`)
- Отображается доменное имя (`ansible_domain`)

**Запуск:**
```bash
ansible-playbook playbook3_motd_modified.yml
```

***

### setup_apache.yml — Установка Apache (с использованием роли)

Устанавливает и настраивает веб-сервер **Apache2** через роль `apache_setup`. После установки выполняет финальную проверку доступности всех хостов группы.

**Что делает:**
- Вызывает роль `apache_setup` (см. ниже)
- В `post_tasks`: проверяет HTTP-доступность (`uri` модуль) всех хостов группы `my_vms` по порту 80
- Выводит итоговые результаты проверки

**Запуск:**
```bash
ansible-playbook setup_apache.yml
```

***

## Роль: apache_setup

Многоразовая роль для установки и настройки Apache на Debian/Ubuntu.

### Переменные (`roles/apache_setup/vars/main.yml`)

| Переменная | Значение |
|---|---|
| `apache_package` | `apache2` |
| `apache_service` | `apache2` |
| `apache_conf_dir` | `/etc/apache2/sites-available` |
| `apache_user` | `www-data` |
| `apache_group` | `www-data` |

### Задачи (`tasks/main.yml`)

1. Установка пакета `apache2`
2. Создание директории `/var/www/ansible-site` (только Debian)
3. Деплой `index.html` из Jinja2-шаблона → `/var/www/html/index.html`
4. Деплой VirtualHost-конфига → `/etc/apache2/sites-available/000-default.conf`
5. Включение и запуск сервиса через `systemd`
6. Открытие порта 80 в `ufw` (только Ubuntu)
7. Проверка доступности сайта через HTTP (с управляющего хоста)

### Обработчики (`handlers/main.yml`)

- **`restart apache`** — перезапускает сервис Apache при изменении конфига или `index.html`

### Шаблоны

**`000-default.conf.j2`** — конфигурация VirtualHost:
- `ServerName` и `ServerAlias` подставляются из фактов Ansible (`ansible_fqdn`, `ansible_hostname`)
- `DocumentRoot`: `/var/www/html`
- Подключён модуль `mod_expires` для кэширования

**`index.html.j2`** — главная страница с системной информацией:
- Hostname, IP-адрес, ОС
- CPU (модель, кол-во ядер, vCPU)
- Оперативная память (GB)
- Состояние дискового пространства
- Текущие дата и время

***

## Требования

- **Ansible** >= 2.9
- **Python** на управляемых хостах
- Управляемые хосты: **Debian/Ubuntu** (плейбуки используют `apt`, `ufw`, `apache2`)
- Группа хостов `my_vms` должна быть описана в inventory-файле

### Пример inventory (`inventory.ini`)

```ini
[my_vms]
server1 ansible_host=192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
server2 ansible_host=192.168.1.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
```

***

## Быстрый старт

```bash
# 1. Клонировать репозиторий
git clone https://github.com/henqbro/ansible-playbooks.git
cd ansible-playbooks

# 2. Проверить доступность хостов
ansible my_vms -i inventory.ini -m ping

# 3. Запустить нужный плейбук
ansible-playbook -i inventory.ini setup_apache.yml
```

***

## Обзор плейбуков

| Плейбук | Назначение | Требует `become` |
|---|---|---|
| `playbook1_download_extract.yml` | Скачивание и распаковка Kafka | ✅ |
| `playbook2_tuned.yml` | Установка и настройка tuned | ✅ |
| `playbook3_motd.yml` | Настройка MOTD (базовый) | ✅ |
| `playbook3_motd_modified.yml` | Настройка MOTD (расширенный) | ✅ |
| `setup_apache.yml` | Установка Apache через роль | ✅ |

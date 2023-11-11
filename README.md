# PostgreSQL HA Кластер с Patroni и etcd

> Автоматизированное развертывание высокодоступного PostgreSQL кластера с использованием Patroni и etcd

## 📋 Содержание

- [Структура проекта](#структура-проекта)
- [Описание ролей](#описание-ролей)
- [Описание плейбуков](#описание-плейбуков)
- [Инвентарь и переменные](#инвентарь-и-переменные)
- [Команды развертывания](#команды-развертывания)
- [Проверка работоспособности](#проверка-работоспособности)
- [Тестирование failover](#тестирование-failover)
- [Использование тегов](#использование-тегов)
- [Безопасность](#безопасность)
- [Устранение неполадок](#устранение-неполадок)

## 🏗 Структура проекта

```
Ansible/Task-5/
├── playbooks/                    # Плейбуки для развертывания и тестирования
│   ├── deploy-cluster.yml        # Главный плейбук (полное развертывание)
│   ├── deploy-etcd.yml           # Развертывание etcd кластера
│   ├── deploy-postgresql.yml     # Установка PostgreSQL
│   ├── deploy-patroni.yml        # Настройка Patroni
│   ├── verify-cluster.yml        # Проверка работоспособности
│   └── test-failover.yml         # Тестирование автоматического failover
│
├── roles/                        # Роли Ansible
│   ├── etcd/                     # Роль для etcd кластера
│   │   ├── defaults/main.yml     # Переменные по умолчанию
│   │   ├── tasks/main.yml        # Основные задачи
│   │   ├── templates/            # Шаблоны конфигурации
│   │   └── handlers/main.yml     # Обработчики событий
│   │
│   ├── postgresql/               # Роль для PostgreSQL
│   │   ├── defaults/main.yml
│   │   ├── tasks/main.yml
│   │   ├── templates/
│   │   └── handlers/main.yml
│   │
│   └── patroni/                  # Роль для Patroni
│       ├── defaults/main.yml
│       ├── tasks/main.yml
│       ├── templates/
│       └── handlers/main.yml
│
├── inventories/dev/              # Инвентарь для dev окружения
│   ├── hosts                     # Список хостов
│   ├── group_vars/               # Переменные для групп
│   │   ├── etcd.yml
│   │   ├── postgresql.yml
│   │   └── patroni.yml
│   └── host_vars/                # Переменные для отдельных хостов
│       ├── etcd1.yml
│       ├── etcd2.yml
│       ├── etcd3.yml
│       ├── node1.yml
│       └── node2.yml
│
└── .ansible-lint                 # Конфигурация линтера
```

## 🔧 Описание ролей

### Роль etcd

**Назначение:** Развертывание высокодоступного etcd кластера

**Компоненты:**
- Установка etcd v3.5.15
- Генерация и настройка TLS сертификатов
- Настройка кластера с 3 нодами
- Systemd unit для автозапуска

**Основные задачи:**
- Создание директорий для etcd
- Скачивание и распаковка etcd
- Генерация CA и серверных/клиентских сертификатов
- Создание конфигурационного файла
- Запуск и проверка сервиса

### Роль PostgreSQL

**Назначение:** Установка и базовая настройка PostgreSQL

**Компоненты:**
- Установка PostgreSQL 16
- Создание директорий данных
- Настройка конфигурации для репликации
- Создание пользователей

**Основные задачи:**
- Установка пакетов PostgreSQL
- Инициализация кластера БД
- Настройка `pg_hba.conf` для репликации
- Настройка параметров PostgreSQL
- Создание пользователей (superuser, replication)

### Роль Patroni

**Назначение:** Настройка Patroni для управления PostgreSQL кластером

**Компоненты:**
- Установка Python 3.12
- Установка Patroni 3.3.2
- Настройка подключения к etcd
- Конфигурация REST API

**Основные задачи:**
- Установка и компиляция Python 3.12
- Создание виртуального окружения
- Установка Patroni и зависимостей
- Копирование сертификатов etcd
- Создание конфигурации Patroni
- Настройка systemd unit
- Запуск сервиса

## 📚 Описание плейбуков

### `deploy-cluster.yml`

Главный плейбук для полного развертывания кластера.

**Этапы:**
1. Развертывание etcd кластера (3 ноды)
2. Установка PostgreSQL
3. Настройка Patroni
4. Финальные проверки работоспособности

### `deploy-etcd.yml`

Развертывание только etcd кластера.

**Включает:**
- Применение роли etcd
- Проверку здоровья endpoint
- Проверку списка членов кластера

### `deploy-postgresql.yml`

Установка и настройка PostgreSQL.

**Включает:**
- Применение роли postgresql
- Проверку установки
- Проверку директорий данных

### `deploy-patroni.yml`

Настройка Patroni для управления PostgreSQL.

**Включает:**
- Применение роли patroni
- Проверку REST API
- Проверку статуса кластера

### `verify-cluster.yml`

Комплексная проверка работоспособности всего кластера.

**Проверяет:**
- Здоровье etcd кластера
- Статус Patroni сервиса
- REST API Patroni
- Статус репликации PostgreSQL
- Подключение к БД

### `test-failover.yml`

Тестирование автоматического переключения при отказе лидера.

**Выполняет:**
- Определение текущего лидера
- Остановку сервиса на лидере
- Ожидание автоматического failover
- Проверку нового лидера
- Восстановление остановленной ноды

## 📦 Инвентарь и переменные

### Структура инвентаря

```ini
[etcd]
etcd1 ansible_host=185.246.222.200
etcd2 ansible_host=185.246.222.205
etcd3 ansible_host=185.246.222.203

[postgresql]
node1 ansible_host=185.246.222.200
node2 ansible_host=185.246.222.205

[patroni]
node1 ansible_host=185.246.222.200
node2 ansible_host=185.246.222.205
```

### Основные переменные

#### `group_vars/etcd.yml`

```yaml
etcd_version: v3.5.15
etcd_data_dir: /var/lib/etcd/default
etcd_tls_enabled: true
etcd_cluster_token: etcd_scope
```

#### `group_vars/postgresql.yml`

```yaml
postgresql_version: 16
postgresql_data_dir: /data/16
postgresql_port: 5432
postgresql_superuser: postgres
postgresql_replication_user: replicator
```

#### `group_vars/patroni.yml`

```yaml
patroni_version: 3.3.2
patroni_scope: patroni_cluster
patroni_restapi_listen: 0.0.0.0:8008
patroni_python_version: 3.12
```

#### `host_vars` (примеры)

**etcd1.yml:**
```yaml
etcd_name: etcd1
is_ca_node: true  # Первая нода генерирует CA
```

**node1.yml:**
```yaml
patroni_node_name: node1
patroni_priority: 100  # Предпочтительный лидер
```

## 🚀 Команды развертывания

### Полное развертывание

```bash
# Развертывание всего кластера с нуля
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml
```

### Поэтапное развертывание

```bash
# Только etcd кластер
ansible-playbook -i inventories/dev/hosts playbooks/deploy-etcd.yml

# Только PostgreSQL
ansible-playbook -i inventories/dev/hosts playbooks/deploy-postgresql.yml

# Только Patroni
ansible-playbook -i inventories/dev/hosts playbooks/deploy-patroni.yml
```

### Использование тегов

```bash
# Только установка etcd
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --tags "etcd_setup"

# Только настройка сертификатов etcd
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --tags "etcd_certs"

# Только установка PostgreSQL
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --tags "db_setup"

# Только настройка Patroni
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --tags "patroni_setup"

# Только проверки
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --tags "verify"
```

### Проверка без изменений (dry-run)

```bash
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --check --diff
```

## ✅ Проверка работоспособности

### Автоматическая проверка

```bash
# Полная проверка всего кластера
ansible-playbook -i inventories/dev/hosts playbooks/verify-cluster.yml

# Только проверка etcd
ansible-playbook -i inventories/dev/hosts playbooks/verify-cluster.yml \
  --tags verify_etcd

# Только проверка Patroni
ansible-playbook -i inventories/dev/hosts playbooks/verify-cluster.yml \
  --tags verify_patroni
```

### Ручная проверка

#### Проверка etcd кластера

```bash
ssh root@185.246.222.200

etcdctl --cacert=/etc/default/etcd/.tls/ca.crt \
        --cert=/etc/default/etcd/.tls/etcd-client.crt \
        --key=/etc/default/etcd/.tls/etcd-client.key \
        --endpoints=https://185.246.222.200:2379 \
        endpoint health
```

#### Проверка статуса Patroni кластера

```bash
ssh root@185.246.222.200

/opt/patroni/venv/bin/patronictl -c /etc/patroni/config.yml list
```

#### Проверка репликации PostgreSQL

```bash
sudo -u postgres psql -c \
  "SELECT client_addr, state, sync_state FROM pg_stat_replication;"
```

#### Проверка REST API Patroni

```bash
curl -u patroni:patroni_api_password \
  http://185.246.222.200:8008/patroni
```

## 🔄 Тестирование failover

### Автоматический failover

```bash
# Тест автоматического переключения при отказе лидера
ansible-playbook -i inventories/dev/hosts playbooks/test-failover.yml
```

**Этот плейбук выполнит:**
1. Определит текущего лидера
2. Остановит сервис Patroni на лидере
3. Дождется автоматического переключения (30 сек)
4. Проверит нового лидера
5. Запустит остановленный сервис
6. Проверит восстановление ноды как реплики

### Ручной switchover

```bash
# Переключение на конкретную ноду
ansible-playbook -i inventories/dev/hosts playbooks/test-failover.yml \
  --tags manual_failover \
  -e "target_node=node2"
```

Или напрямую через patronictl:

```bash
/opt/patroni/venv/bin/patronictl -c /etc/patroni/config.yml \
  switchover --master node1 --candidate node2 --force
```

## 🏷 Использование тегов

### Доступные теги

#### Глобальные теги

- `etcd_setup` - Весь процесс установки etcd
- `db_setup` - Весь процесс установки PostgreSQL
- `patroni_setup` - Весь процесс установки Patroni
- `verify` - Все проверки
- `full_deploy` - Полное развертывание

#### Теги etcd

- `etcd_install` - Установка etcd
- `etcd_certs` - Генерация сертификатов
- `etcd_config` - Создание конфигурации
- `etcd_verify` - Проверка etcd
- `verify_etcd` - Проверка etcd (в verify-cluster.yml)

#### Теги PostgreSQL

- `postgresql_install` - Установка PostgreSQL
- `postgresql_config` - Настройка PostgreSQL
- `postgresql_verify` - Проверка PostgreSQL

#### Теги Patroni

- `patroni_python` - Установка Python
- `patroni_install` - Установка Patroni
- `patroni_config` - Настройка Patroni
- `patroni_verify` - Проверка Patroni
- `verify_patroni` - Проверка Patroni (в verify-cluster.yml)

#### Теги тестирования

- `test_failover` - Автоматический тест failover
- `manual_failover` - Ручной switchover (с флагом --tags never)

### Примеры использования

```bash
# Только сертификаты etcd
ansible-playbook -i inventories/dev/hosts playbooks/deploy-etcd.yml \
  --tags etcd_certs

# Только проверки без установки
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --tags verify

# Пропустить проверки
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --skip-tags verify
```

## 🔒 Безопасность

### ⚠️ Важные замечания

> **КРИТИЧНО:**

### Пароли в открытом виде

Следующие файлы содержат пароли в открытом виде:

**`inventories/dev/group_vars/postgresql.yml`**
- `postgresql_superuser_password`
- `postgresql_replication_password`
- `postgresql_admin_password`

**`inventories/dev/group_vars/patroni.yml`**
- `patroni_restapi_auth_password`

### Шифрование с Ansible Vault

```bash
# Создание зашифрованного файла
ansible-vault create inventories/dev/group_vars/vault.yml

# Шифрование существующего файла
ansible-vault encrypt inventories/dev/group_vars/postgresql.yml

# Редактирование зашифрованного файла
ansible-vault edit inventories/dev/group_vars/postgresql.yml

# Запуск плейбука с vault
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --ask-vault-pass

# Или использование файла с паролем
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml \
  --vault-password-file ~/.vault_pass
```

### TLS сертификаты

etcd использует самоподписанные сертификаты:
- CA сертификат генерируется на etcd1
- Серверные сертификаты для каждой ноды
- Клиентские сертификаты для подключений

**Расположение:**
```
/etc/default/etcd/.tls/
├── ca.crt
├── {hostname}.crt
├── {hostname}.key
├── etcd-client.crt
└── etcd-client.key
```

## 🔍 Устранение неполадок

### Проверка логов

```bash
# Логи etcd
journalctl -u etcd -f

# Логи Patroni
journalctl -u patroni -f
tail -f /data/log/patroni/patroni.log

# Логи PostgreSQL
tail -f /data/log/postgresql-*.log
```

### Частые проблемы

#### 1. etcd не может подключиться к другим нодам

**Решение:**
- Проверьте firewall правила
- Проверьте сертификаты: `ls -la /etc/default/etcd/.tls/`
- Проверьте `etcd_cluster_nodes` в `group_vars/etcd.yml`

#### 2. Patroni не может подключиться к etcd

**Решение:**
- Проверьте сертификаты: `ls -la /etc/patroni/certs/`
- Проверьте настройки etcd в `/etc/patroni/config.yml`
- Проверьте доступность etcd: `etcdctl endpoint health`

#### 3. PostgreSQL не запускается под управлением Patroni

**Решение:**
- Остановите PostgreSQL если он запущен отдельно
- Проверьте права на `/data/16`: `chown -R postgres:postgres /data/16`
- Проверьте логи Patroni

#### 4. Репликация не работает

**Решение:**
- Проверьте `pg_stat_replication` на мастере
- Проверьте сетевое подключение между нодами
- Проверьте пароль replication пользователя

### Команды диагностики

```bash
# Проверка статуса всех сервисов
ansible all -i inventories/dev/hosts -m systemd \
  -a "name=etcd" --become

ansible postgresql -i inventories/dev/hosts -m systemd \
  -a "name=patroni" --become

# Проверка подключения
ansible all -i inventories/dev/hosts -m ping

# Сбор фактов о системе
ansible all -i inventories/dev/hosts -m setup
```

### Полная переустановка

Если нужно начать с чистого листа:

```bash
# 1. Остановите сервисы
systemctl stop patroni postgresql etcd

# 2. Удалите данные
rm -rf /var/lib/etcd/default/*
rm -rf /data/16/*
rm -rf /opt/patroni/*

# 3. Запустите развертывание заново
ansible-playbook -i inventories/dev/hosts playbooks/deploy-cluster.yml
```

## 📊 Архитектура кластера

### etcd кластер

| Нода  | IP              | Порт | Роль       |
|-------|-----------------|------|------------|
| etcd1 | 185.246.222.200 | 2379 | CA нода    |
| etcd2 | 185.246.222.205 | 2379 | Член       |
| etcd3 | 185.246.222.203 | 2379 | Член       |

### PostgreSQL/Patroni кластер

| Нода  | IP              | Порт | Приоритет |
|-------|-----------------|------|-----------|
| node1 | 185.246.222.200 | 5432 | 100       |
| node2 | 185.246.222.205 | 5432 | 90        |

### Характеристики

- **PostgreSQL:** версия 16
- **Patroni:** версия 3.3.2
- **etcd:** версия 3.5.15
- **Python:** версия 3.12
- **TLS:** включен для etcd
- **Синхронная репликация:** включена
- **REST API Patroni:** порт 8008

## 📚 Дополнительные ресурсы

### Документация

- [etcd](https://etcd.io/docs/)
- [Patroni](https://patroni.readthedocs.io/)
- [PostgreSQL](https://www.postgresql.org/docs/)

### Мониторинг

- Patroni REST API: `http://{host}:8008/`
- etcd metrics: `https://{host}:2379/metrics`


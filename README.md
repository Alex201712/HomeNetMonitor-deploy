# HomeNetMonitor

HomeNetMonitor — сервис для мониторинга локальной сети на Python с ARP-сканированием (Scapy), хранением белого списка в SQLite и уведомлениями в Telegram.

Репозиторий: `Alex201712/HomeNetMonitor`  
Образ: `ghcr.io/alex201712/homenet-monitor:latest`

## Возможности

- ARP-сканирование по CIDR (например, `192.168.1.0/24`).
- Белый список доверенных устройств в SQLite.
- Уведомление о новом MAC, которого нет в белом списке.
- Опциональное уведомление о смене IP доверенного устройства.
- Запуск в Docker с `network_mode: host`.
- Автосборка и публикация образа в GHCR через GitHub Actions.
- Автообновление на сервере через Watchtower.

## Настройка

1. Скопируйте `.env.example` в `.env`.
2. Заполните переменные:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
   - `SCAN_CIDR`
   - `SCAN_INTERVAL_SEC`
   - `NETWORK_INTERFACE`
   - `DB_PATH`
   - `NOTIFY_IP_CHANGE`
   - `LOG_LEVEL`
   - `PASSIVE_SNIFF_SEC` (optional, default `0`)
   - `ROUTER_LEASES_FILE` (optional)
   - `ROUTER_CLIENTS_URL` (optional)
   - `ROUTER_CLIENTS_TIMEOUT_SEC` (optional, default `5`)

## Локальный запуск (без Docker)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export PYTHONPATH=src
python -m homenet_monitor run
```

## CLI белого списка

```bash
python -m homenet_monitor trust add --mac aa:bb:cc:dd:ee:ff --name "Router" --ip 192.168.1.1
python -m homenet_monitor trust list
python -m homenet_monitor trust remove --mac aa:bb:cc:dd:ee:ff
```

## Docker / OMV

```bash
docker compose up -d
```

`docker-compose.yml` уже включает:
- `network_mode: host`
- `cap_add: NET_ADMIN, NET_RAW`
- volume `./data:/data` для хранения SQLite
- сервис Watchtower для автообновления образа

## Telegram команды

При запуске мониторинга бот также принимает команды в разрешённом `TELEGRAM_CHAT_ID`.

- `/help` — показать список команд на русском языке
- `/wl_list` — вывести белый список
- `/unknown` — вывести подключенные устройства, которых нет в белом списке
- `/wl_add <MAC> <Название> [IP]` — добавить устройство в белый список
- `/wl_remove <MAC>` — удалить устройство из белого списка
- `/wl_name <MAC> <Новое название>` — изменить название устройства

Бот отправляет reply-клавиатуру с кнопками основных команд, поэтому команды можно выбирать нажатием, без ручного ввода.

Дополнительные env-переменные:

- `TELEGRAM_COMMANDS_ENABLED=true|false` — включить/выключить обработку входящих команд
- `TELEGRAM_POLL_TIMEOUT_SEC=20` — таймаут long polling для `getUpdates`
- `PASSIVE_SNIFF_SEC=0` — длительность пассивного sniff в секундах (`0` отключает источник)
- `ROUTER_LEASES_FILE=/path/to/dnsmasq.leases` — путь к файлу аренды DHCP роутера
- `ROUTER_CLIENTS_URL=http://router.local/api/clients` — URL JSON API со списком клиентов роутера
- `ROUTER_CLIENTS_TIMEOUT_SEC=5` — timeout запроса к API роутера (секунды)

## GitHub Actions

Workflow `.github/workflows/docker-image.yml`:
- запускается при пуше в `main`,
- собирает и публикует образ в GHCR,
- опционально отправляет Telegram-уведомление, если заданы секреты:
  - `TELEGRAM_BOT_TOKEN`
  - `TELEGRAM_CHAT_ID`

## Distribution Plan

See detailed roadmap in [docs/distribution-plan.md](docs/distribution-plan.md).

<p>
  <a href="https://github.com/Malinp788"><img src="assets/header.svg" alt="Hyperliquid, запуск non-validator ноды в testnet" width="100%"></a>
</p>

# Hyperliquid Non-Validator Node: пошаговое руководство

Гайд поможет развернуть ноду Hyperliquid Testnet на Ubuntu 24.04 LTS. Команды сверены с [официальной документацией](https://github.com/hyperliquid-dex/node).

## Содержание

1. [Требования](#требования)
2. [Подготовка сервера](#подготовка-сервера)
3. [Создание конфигурации](#создание-конфигурации)
4. [Установка hl-visor](#установка-hl-visor)
5. [Запуск через systemd](#запуск-через-systemd)
6. [Запуск вручную](#запуск-вручную)
7. [Мониторинг и логи](#мониторинг-и-логи)
8. [Место на диске](#место-на-диске)
9. [Частые ошибки](#частые-ошибки)
10. [Режим валидатора](#режим-валидатора)

---

## Требования
* Ubuntu 24.04 LTS, другие версии официально не поддерживаются
* 16 vCPU, 128 GB RAM, 500 GB SSD (официальная рекомендация для non-validator)
* Открытые порты **4001 и 4002**
* В гайде все команды выполняются от пользователя `root`

---

## Подготовка сервера
1. Обновляем систему:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl wget gnupg lsb-release zstd unzip python3 python3-pip -y
```
2. Проверяем версию Ubuntu:
```bash
lsb_release -a
```
### Обновление Ubuntu 22.04 до 24.04 (если нужно)
Перед обновлением в файле `/etc/update-manager/release-upgrades` установить `Prompt=normal`.

Перед обновлением сделай резервную копию:
```bash
sudo tar czf /root/backup-etc-$(date +%F).tar.gz /etc
```
Если это Proxmox VM, достаточно создать snapshot средствами Proxmox. После обновления резервную копию можно удалить.

> ⚠️ Выполняй это только на чистой Ubuntu 22.04 без сторонних репозиториев.

```bash
sudo sed -i 's/jammy/noble/g' /etc/apt/sources.list
sudo apt update
sudo apt full-upgrade -y
```
### Вопросы во время установки
Во время установки нужно будет ответить на несколько вопросов системы:
1. Restart services during package upgrades without asking? (разрешить ли автоматически перезапускать службы (service), если во время обновления затронуты системные библиотеки (libc, libssl, libpam и т. д.), рекомендуется ответить "Y".
2. Crontab (Y/I/N/O/D/Z) [default=N] ? если у вас были назначены задания в crontab, то отвечаем "N".
3. What do you want to do about modified configuration file sshd_config? Если ты не менял sshd_config локально, безопасно выбрать "Install the package maintainer's version".

После установки ядра и пакетов перезагрузи сервер:
```bash
sudo reboot
```
```bash
lsb_release -a
```
Ожидаемый вывод:
 - No LSB modules are available.
 - Distributor ID: Ubuntu
 - Description:    Ubuntu 24.04.3 LTS
 - Release:        24.04
 - Codename:       noble

---

## Создание конфигурации
Файл `visor.json` должен лежать в домашней папке, рядом с `hl-visor`:
```bash
echo '{"chain": "Testnet"}' > ~/visor.json
```
---

## Установка hl-visor
1. Импорт публичного ключа Hyperliquid. Он нужен и для проверки `hl-visor`, и для того, чтобы `hl-visor` сам проверял `hl-node`:
```bash
cd ~
curl -O https://raw.githubusercontent.com/hyperliquid-dex/node/main/pub_key.asc
gpg --import pub_key.asc
```
2. Загрузка `hl-visor` и проверка подписи:
```bash
curl -L https://binaries.hyperliquid-testnet.xyz/Testnet/hl-visor -o ~/hl-visor
curl -L https://binaries.hyperliquid-testnet.xyz/Testnet/hl-visor.asc -o ~/hl-visor.asc
gpg --verify ~/hl-visor.asc ~/hl-visor
```
В выводе должна быть строка `Good signature from "Hyperliquid <notices@hyperfoundation.org>"`. Предупреждение `This key is not certified with a trusted signature` допустимо.

3. Сделать файл исполняемым и проверить версию:
```bash
chmod a+x ~/hl-visor
~/hl-visor --version
```
4. Удалить лишнее:
```bash
rm ~/hl-visor.asc ~/pub_key.asc
```
> `hl-node` отдельно ставить не нужно: `hl-visor` сам скачивает его, проверяет подпись и запускает.

---

## Запуск через systemd
1. Создать файл `/etc/systemd/system/hl-visor.service`:
```bash
sudo tee /etc/systemd/system/hl-visor.service > /dev/null <<EOF
[Unit]
Description=Hyperliquid hl-visor Non-Validator
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root
Environment=HOME=/root
ExecStart=/root/hl-visor run-non-validator --serve-eth-rpc --serve-info --replica-cmds-style recent-actions
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF
```
2. Включить и запустить сервис:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hl-visor.service
sudo systemctl status hl-visor -l
```

### Флаги

| Флаг | Что делает |
|:--|:--|
| `--serve-eth-rpc` | EVM RPC на `http://localhost:3001/evm` |
| `--serve-info` | info API на `http://localhost:3001/info` |
| `--replica-cmds-style` | что писать в `replica_cmds`: `actions` (по умолчанию), `actions-and-responses` или `recent-actions` (только два последних файла) |
| `--write-trades` | записывает сделки |
| `--write-fills` | записывает исполнения, заменяет `--write-trades` |
| `--write-order-statuses` | записывает статусы ордеров, данных может быть очень много |

---

## Запуск вручную
Сначала останови сервис, чтобы не запустить две копии ноды:
```bash
sudo systemctl stop hl-visor
~/hl-visor run-non-validator --serve-eth-rpc --serve-info
```
---

## Мониторинг и логи
Логи в реальном времени:
```bash
journalctl -u hl-visor -f
```
Строки `applied block X` означают, что нода получает свежие блоки.

Последний блок через EVM RPC:
```bash
curl -X POST --header 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["latest",false],"id":1}' \
  http://localhost:3001/evm
```
Количество peers, к которым подключалась нода:
```bash
journalctl -u hl-visor | grep "connected to abci stream from" | awk '{print $NF}' | sort -u | wc -l
```
Управление сервисом:
```bash
sudo systemctl restart hl-visor
sudo systemctl stop hl-visor
sudo systemctl status hl-visor -l
```
---

## Место на диске
По официальным данным, с настройками по умолчанию нода пишет около 100 GB в день в `~/hl/data`. Следи за размером папки и удаляй или архивируй старые файлы:
```bash
du -sh ~/hl/data/*
```
---

## Частые ошибки
* `missing file: visor_abci_state.json`: нормально при первом запуске, файл появится после синхронизации
* `early eof` или `no quorum app hash`: нода ещё не синхронизировалась
* `Failed to determine user credentials`: проверь, что в systemd указано `User=root`
* Нода не запускается: посмотри логи дочернего процесса в `~/hl/data/visor_child_stderr/`

---

## Режим валидатора
Для валидатора требования выше: 32 vCPU, 128 GB RAM и 1 TB SSD. Нужны два кошелька (валидатор и подписант), регистрация в сети и открытые порты 4000-4010. Порядок действий описан в официальном разделе [Running a Validating Node](https://github.com/hyperliquid-dex/node#running-a-validating-node).

> Никому не показывай приватные ключи и храни резервную копию в безопасном месте.

---

Другие гайды и мои валидаторы: [профиль Monika](https://github.com/Malinp788)

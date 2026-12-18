# Shadowrocket VPN Configs

Публичные example-конфиги Shadowrocket, приближенные к общей routing-логике Clash/Stash.

## Что внутри

- `sr_nonru_basic.example.conf` - Abroad-профиль: российские сервисы идут через `RU-PROXY`, глобальные сервисы остаются `DIRECT` или используют отдельную foreign proxy-группу.
- `sr_ru_geo.example.conf` - Russia-профиль: российские сервисы идут `DIRECT`, иностранные ограниченные сервисы идут через `PROXY` / `LOW-RESTRICT-FOREIGN`.

## Как использовать

1. Скопируйте нужный `*.example.conf` в рабочий Shadowrocket config.
2. Подключите свою подписку/серверы в Shadowrocket.
3. Настройте proxy-группы под имена и фильтры своих нод.
4. Проверьте работу ключевых приложений через Shadowrocket logs.

## macOS DNS preflight

На macOS перед использованием TUN/DNS-перехвата проверьте, что legacy resolver
file существует:

```sh
ls -l /etc/resolv.conf /var/run/resolv.conf
```

Если `/etc/resolv.conf` отсутствует, создайте стандартную ссылку:

```sh
sudo ln -sf /var/run/resolv.conf /etc/resolv.conf
```

Это системная настройка macOS, а не правило Shadowrocket. Она нужна для
совместимости клиентов, которые в TUN/DNS-сценариях читают legacy resolver file.

## Cisco / Enterprise VPN

Если Shadowrocket работает одновременно с Cisco Secure Client / AnyConnect,
держите корпоративные private CIDR в `skip-proxy`, но убирайте их из
`tun-excluded-routes`:

```ini
skip-proxy = 192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,localhost,*.local,captive.apple.com
tun-excluded-routes = 100.64.0.0/10,127.0.0.0/8,169.254.0.0/16,192.0.0.0/24,192.0.2.0/24,192.88.99.0/24,198.51.100.0/24,203.0.113.0/24,224.0.0.0/4,255.255.255.255/32,239.255.255.250/32
```

Для домашней сети можно добавить только узкий локальный subnet, например
`192.168.50.0/24`, в `tun-excluded-routes`. Не добавляйте туда весь
`192.168.0.0/16`, если Cisco должен вести корпоративные `192.168.x.x` сети.

Проверка и общая модель описаны в `vpn-set-rules`:
`docs/enterprise-vpn-coexistence.md`.

## Безопасность

Реальные `.conf`, базы Shadowrocket и локальные server IDs не отслеживаются Git. В публичный репозиторий попадают только переносимые examples.

## Проверка подписки и группы RU

В настройках подписки используйте User-Agent Shadowrocket и обновите список. Проверьте, что активный профиль содержит актуальный policy-regex-filter и не привязан к прежним идентификаторам серверов.

Группа RU принимает названия с Russia, Россия или 🇷🇺 без обязательного суффикса. В Abroad правила российских сервисов используют эту группу через RU-PROXY или RU-SITES, в Russia идут напрямую. Для географических ограничений отдельно проверьте страну выхода.

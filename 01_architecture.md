# Architecture

## Общая схема

ESP32-CAM
│
├── UDP MJPEG ─────► viewer_udp_mjpeg_aruco_range.py
│                         │
│                         ▼
│                    event_bus (WS)
│                         │
│                         ▼
│                        GUI
│
└── BLE ─────► ble_broker ─────► service_manager ─────► trainctl

## Компоненты

### event_bus

* WebSocket сервер (ws://127.0.0.1:8765)
* Центральная шина событий

### service_manager

* Оркестратор процессов
* Запускает сервисы
* Управляет lifecycle

### ble_broker

* Сканирование BLE устройств
* Provisioning
* Reconnect loop

### trainctl

* Управление LEGO поездом через BLE

### viewer_udp_mjpeg_aruco_range

* Приём видео
* Сборка кадров
* ArUco детекция
* Distance estimation

### ws_console

* WebSocket сервер для логов
* Heartbeat
* Команды

## Важное правило

Camera и LEGO должны объединяться в один train section независимо от порядка подключения


# Services

## service_manager.py

* Запускает:

  * event_bus
  * ble_broker
  * GUI
* Спавнит per-device сервисы
* Управляет портами

## ble_broker.py

* BLE scan loop (каждые ~2 секунды)
* Provisioning устройств
* Подключение и реконнект

## viewer_udp_mjpeg_aruco_range.py

* Принимает UDP пакеты
* Собирает MJPEG кадры
* Детектит ArUco
* Считает дистанцию
* EMA фильтрация

## ws_console.py

* WebSocket сервер
* Логирование
* Heartbeat (♥ hb)
- FOTA управление (инициация OTA обновлений)

## trainctl

* BLE управление LEGO
* Команды движения:

  * forward
  * backward
  * stop


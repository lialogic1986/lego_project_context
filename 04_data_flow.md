# Data Flow

## Видео

ESP32-CAM
→ UDP packets
→ viewer_udp_mjpeg
→ ArUco detection
→ event_bus
→ GUI

## BLE

ESP32 / LEGO
→ ble_broker
→ provisioning
→ service_manager
→ trainctl

## Логи

ws_console
→ event_bus
→ GUI terminal


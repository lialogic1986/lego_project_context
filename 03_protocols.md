# Protocols

## BLE Provisioning

Service UUID:
0110a133-147b-6e92-264d-8b6f2b107c9a

Characteristics:

* INFO
* CFG_RX
* STATUS_TX
* CMD

Provisioning:

* выполняется при каждом старте
* полный конфиг передаётся каждый раз

---

## LEGO BLE Control

Characteristic:
00001624-1212-efde-1623-785feabcd123

Command example:
[0x08, 0x00, 0x81, port, 0x11, 0x51, 0x00, power]

---

## UDP Video

* MJPEG over UDP
* Resolution: ~320x240
* FPS: до 50

Header format:
!2sHHHHH

Frame timeout:
~1.2s

---

## Event Bus

WebSocket:
ws://127.0.0.1:8765

Events:

* camera_connected
* lego_connected
* heartbeat
* logs

## FOTA (OTA update)

Transport:
- WebSocket (control plane)

Device:
- ESP-IDF OTA

Flow:
- command → ws_console → device → OTA → reboot

